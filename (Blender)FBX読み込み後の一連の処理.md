FBX読み込み後の一連の処理を自動化するBlenderスクリプトを作成します。FBX読み込み後の一連の処理を自動化するスクリプトを作成しました。このスクリプトは以下の処理を順次実行します：

## 実行される処理

1. **オブジェクト全選択** - シーン内のすべてのメッシュオブジェクトを選択
2. **スマートUV投影** - 各オブジェクトに対してUV展開を実行
3. **テクスチャ新規作成** - 1024x1024のPNGテクスチャを作成
4. **マテリアル設定** - Principled BSDFノードベースのマテリアルを作成・割り当て
5. **テクスチャ保存** - 作成したPNGファイルをディスクに保存
6. **FBXエクスポート** - 処理済みモデルをFBXファイルとしてエクスポート

## 主な機能

### 1. 基本処理関数
- `fbx_post_processing()` - 既に読み込まれたオブジェクトに対して後処理を実行

### 2. 統合処理関数
- `load_and_process_fbx()` - FBX読み込みから後処理まで一括実行

### 3. バッチ処理関数
- `batch_process_fbx_folder()` - フォルダ内の全FBXファイルを一括処理

## カスタマイズ可能な設定

- **テクスチャサイズ**: 1024x1024（デフォルト）から任意のサイズに変更可能
- **テクスチャ名**: 自由に設定可能
- **出力パス**: 自動設定または手動指定
- **UV投影設定**: 角度制限、マージンなどの調整

## 使用方法

1. **単体処理**: 既に読み込まれたオブジェクトの処理
2. **ファイル指定**: 特定のFBXファイルを読み込んで処理
3. **バッチ処理**: フォルダ内の複数FBXファイルを一括処理

このスクリプトにより、FBXモデルの読み込みからテクスチャ付きモデルのエクスポートまでの工程を完全自動化できます。処理結果は元のファイルと同じディレクトリ（または指定ディレクトリ）に保存されます。

import bpy
import bmesh
import os
from mathutils import Vector

def fbx_post_processing(texture_name="generated_texture", texture_size=1024, 
                       output_texture_path=None, output_fbx_path=None):
    """
    FBX読み込み後の一連の処理を自動実行
    
    Args:
        texture_name: 作成するテクスチャの名前
        texture_size: テクスチャサイズ（デフォルト1024x1024）
        output_texture_path: テクスチャ保存パス
        output_fbx_path: FBXエクスポートパス
    """
    
    try:
        # ステップ1: オブジェクトを全選択
        print("ステップ1: オブジェクトを全選択")
        bpy.ops.object.select_all(action='SELECT')
        
        # メッシュオブジェクトのみを対象とする
        mesh_objects = [obj for obj in bpy.context.selected_objects if obj.type == 'MESH']
        
        if not mesh_objects:
            print("エラー: メッシュオブジェクトが見つかりません")
            return False
        
        print(f"処理対象: {len(mesh_objects)}個のメッシュオブジェクト")
        
        # ステップ2: UV展開（スマートUV投影）
        print("ステップ2: UV展開を実行")
        
        # 各メッシュオブジェクトに対してUV展開を実行
        for obj in mesh_objects:
            # オブジェクトを選択してアクティブに設定
            bpy.context.view_layer.objects.active = obj
            bpy.ops.object.select_all(action='DESELECT')
            obj.select_set(True)
            
            # エディットモードに切り替え
            bpy.ops.object.mode_set(mode='EDIT')
            
            # 全ての面を選択
            bpy.ops.mesh.select_all(action='SELECT')
            
            # 既存のUVマップがあれば削除
            if obj.data.uv_layers:
                obj.data.uv_layers.clear()
            
            # スマートUV投影を実行
            bpy.ops.uv.smart_project(
                angle_limit=1.15192,  # 66度
                island_margin=0.02,   # アイランド間のマージン
                area_weight=0.0,      # エリア重み
                correct_aspect=True   # アスペクト比補正
            )
            
            # オブジェクトモードに戻る
            bpy.ops.object.mode_set(mode='OBJECT')
            
            print(f"UV展開完了: {obj.name}")
        
        # ステップ3: 1024x1024のPNGテクスチャを新規作成
        print("ステップ3: 新規テクスチャを作成")
        
        # 新しいイメージを作成
        texture_image = bpy.data.images.new(
            name=texture_name,
            width=texture_size,
            height=texture_size,
            alpha=True,  # アルファチャンネルを含む
            float_buffer=False
        )
        
        # デフォルトの白色で塗りつぶし
        texture_image.generated_color = (1.0, 1.0, 1.0, 1.0)  # 白色
        texture_image.file_format = 'PNG'
        
        print(f"テクスチャ作成完了: {texture_name} ({texture_size}x{texture_size})")
        
        # ステップ4: 各オブジェクトのマテリアルにテクスチャを割り当て
        print("ステップ4: マテリアルにテクスチャを割り当て")
        
        for obj in mesh_objects:
            # マテリアルが存在しない場合は新規作成
            if not obj.data.materials:
                material = bpy.data.materials.new(name=f"Material_{obj.name}")
                obj.data.materials.append(material)
            
            # 既存のマテリアルを使用
            material = obj.data.materials[0]
            
            # Principled BSDFシェーダーを使用するようにノードを設定
            material.use_nodes = True
            nodes = material.node_tree.nodes
            links = material.node_tree.links
            
            # 既存のノードをクリア
            nodes.clear()
            
            # Principled BSDFノードを追加
            bsdf_node = nodes.new(type='ShaderNodeBsdfPrincipled')
            bsdf_node.location = (0, 0)
            
            # マテリアル出力ノードを追加
            output_node = nodes.new(type='ShaderNodeOutputMaterial')
            output_node.location = (300, 0)
            
            # テクスチャイメージノードを追加
            tex_node = nodes.new(type='ShaderNodeTexImage')
            tex_node.location = (-300, 0)
            tex_node.image = texture_image
            
            # UVマップノードを追加
            uv_node = nodes.new(type='ShaderNodeUVMap')
            uv_node.location = (-500, 0)
            
            # ノードを接続
            links.new(uv_node.outputs['UV'], tex_node.inputs['Vector'])
            links.new(tex_node.outputs['Color'], bsdf_node.inputs['Base Color'])
            links.new(bsdf_node.outputs['BSDF'], output_node.inputs['Surface'])
            
            print(f"マテリアル設定完了: {obj.name}")
        
        # ステップ5: 作成したPNGファイルを保存
        print("ステップ5: テクスチャファイルを保存")
        
        if output_texture_path is None:
            # デフォルトの保存パスを設定
            blend_filepath = bpy.data.filepath
            if blend_filepath:
                output_texture_path = os.path.join(os.path.dirname(blend_filepath), f"{texture_name}.png")
            else:
                output_texture_path = os.path.join(os.path.expanduser("~"), "Desktop", f"{texture_name}.png")
        
        # テクスチャを保存
        texture_image.filepath_raw = output_texture_path
        texture_image.save()
        
        print(f"テクスチャ保存完了: {output_texture_path}")
        
        # ステップ6: オブジェクトをFBXでエクスポート
        print("ステップ6: FBXファイルをエクスポート")
        
        if output_fbx_path is None:
            # デフォルトのエクスポートパスを設定
            blend_filepath = bpy.data.filepath
            if blend_filepath:
                base_name = os.path.splitext(os.path.basename(blend_filepath))[0]
                output_fbx_path = os.path.join(os.path.dirname(blend_filepath), f"{base_name}_processed.fbx")
            else:
                output_fbx_path = os.path.join(os.path.expanduser("~"), "Desktop", "processed_model.fbx")
        
        # 全てのメッシュオブジェクトを選択
        bpy.ops.object.select_all(action='DESELECT')
        for obj in mesh_objects:
            obj.select_set(True)
        
        # FBXエクスポート
        bpy.ops.export_scene.fbx(
            filepath=output_fbx_path,
            use_selection=True,  # 選択されたオブジェクトのみエクスポート
            apply_scale_options='FBX_SCALE_NONE',
            bake_space_transform=False,
            object_types={'MESH'},
            use_mesh_modifiers=True,
            mesh_smooth_type='OFF',
            use_tspace=True,  # タンジェント空間を使用
            embed_textures=False,  # テクスチャを埋め込まない
            path_mode='AUTO'
        )
        
        print(f"FBXエクスポート完了: {output_fbx_path}")
        
        print("=" * 50)
        print("全ての処理が完了しました！")
        print(f"作成されたファイル:")
        print(f"  テクスチャ: {output_texture_path}")
        print(f"  FBXファイル: {output_fbx_path}")
        print("=" * 50)
        
        return True
        
    except Exception as e:
        print(f"エラーが発生しました: {e}")
        return False

def load_and_process_fbx(input_fbx_path, texture_name="generated_texture", 
                        texture_size=1024, output_dir=None):
    """
    FBXファイルを読み込んで一連の処理を実行する統合関数
    
    Args:
        input_fbx_path: 入力FBXファイルのパス
        texture_name: 作成するテクスチャの名前
        texture_size: テクスチャサイズ
        output_dir: 出力ディレクトリ（Noneの場合は入力ファイルと同じディレクトリ）
    """
    
    try:
        # 既存のオブジェクトを削除
        bpy.ops.object.select_all(action='SELECT')
        bpy.ops.object.delete(use_global=False)
        
        # FBXファイルを読み込み
        print(f"FBXファイルを読み込み中: {input_fbx_path}")
        bpy.ops.import_scene.fbx(filepath=input_fbx_path)
        
        # 出力パスを設定
        if output_dir is None:
            output_dir = os.path.dirname(input_fbx_path)
        
        base_name = os.path.splitext(os.path.basename(input_fbx_path))[0]
        output_texture_path = os.path.join(output_dir, f"{base_name}_{texture_name}.png")
        output_fbx_path = os.path.join(output_dir, f"{base_name}_processed.fbx")
        
        # 後処理を実行
        return fbx_post_processing(
            texture_name=texture_name,
            texture_size=texture_size,
            output_texture_path=output_texture_path,
            output_fbx_path=output_fbx_path
        )
        
    except Exception as e:
        print(f"統合処理でエラーが発生: {e}")
        return False

# バッチ処理用関数
def batch_process_fbx_folder(folder_path, texture_size=1024):
    """
    フォルダ内の全FBXファイルを一括処理
    """
    
    fbx_files = [f for f in os.listdir(folder_path) if f.lower().endswith('.fbx')]
    
    if not fbx_files:
        print("指定フォルダにFBXファイルが見つかりません")
        return False
    
    success_count = 0
    
    for fbx_file in fbx_files:
        input_path = os.path.join(folder_path, fbx_file)
        print(f"\n処理中: {fbx_file}")
        
        if load_and_process_fbx(input_path, texture_size=texture_size):
            success_count += 1
        else:
            print(f"失敗: {fbx_file}")
    
    print(f"\nバッチ処理完了: {success_count}/{len(fbx_files)} ファイルが正常に処理されました")
    return True

# 使用例
def main():
    """
    使用例 - 以下のどれかのコメントを外して使用
    """
    
    # 例1: 既に読み込まれているオブジェクトに対して後処理のみ実行
    # fbx_post_processing(texture_name="my_texture", texture_size=1024)
    
    # 例2: FBXファイルを読み込んで一連の処理を実行
    # input_fbx = r"C:\path\to\your\input.fbx"  # パスを変更してください
    # load_and_process_fbx(input_fbx, texture_name="processed_texture", texture_size=2048)
    
    # 例3: フォルダ内の全FBXファイルを一括処理
    # folder_path = r"C:\path\to\your\folder"  # パスを変更してください
    # batch_process_fbx_folder(folder_path, texture_size=1024)
    
    print("FBX後処理スクリプトが準備されました")
    print("main()関数内の使用例のコメントを外して実行してください")

if __name__ == "__main__":
    main()

# ========================================
# 使用方法:
# 
# 1. このスクリプトをBlenderのテキストエディタに貼り付け
# 2. main()関数内の適切な使用例のコメントを外す
# 3. ファイルパスを実際のパスに変更
# 4. Runボタンでスクリプトを実行
#
# 処理内容:
# - オブジェクト全選択
# - スマートUV投影でUV展開
# - 1024x1024のPNGテクスチャ新規作成
# - マテリアルにテクスチャ割り当て
# - テクスチャファイル保存
# - 処理済みオブジェクトをFBXエクスポート
# ========================================
