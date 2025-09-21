BlenderでFBXファイルを自動的に開くスクリプトを作成いたします。いくつかのバリエーションを提供しますので、用途に応じて選択してください。BlenderでFBXファイルを自動的に開くスクリプトを作成しました。このスクリプトには4つの異なる使用方法が含まれています：

## 主な機能

1. **直接読み込み** - 指定したパスのFBXファイルを直接読み込み
2. **ダイアログ選択** - ファイルダイアログでFBXファイルを選択して読み込み
3. **フォルダ一括読み込み** - 指定フォルダ内のすべてのFBXファイルを読み込み
4. **詳細設定付き読み込み** - スケールや軸設定などの詳細オプション付きで読み込み

## 使用方法

### 方法1: 直接実行
1. Blenderを開く
2. テキストエディタでこのスクリプトを貼り付け
3. `main()`関数内の使用例のコメントアウトを外す
4. ファイルパスを適切に変更
5. Runボタンで実行

### 方法2: メニューから実行
1. スクリプトを実行してオペレータを登録
2. File > Import > "FBX Auto Import" からファイルを選択

## カスタマイズのポイント

- **既存オブジェクト削除**: 必要に応じて`bpy.ops.object.delete()`の行をコメントアウト
- **インポート設定**: スケール、軸の向き、テクスチャ検索などを調整可能
- **エラーハンドリング**: 読み込み失敗時の処理を含む

このスクリプトを使用することで、BlenderでのFBXファイルの読み込み作業を大幅に自動化できます。用途に応じて適切な方法を選択してください。

import bpy
import os
from bpy_extras.io_utils import ImportHelper
from bpy.props import StringProperty
from bpy.types import Operator

# バージョン1: 特定のFBXファイルを直接読み込み
def load_fbx_direct(filepath):
    """
    指定されたパスのFBXファイルを直接読み込む
    """
    try:
        # 既存のオブジェクトを削除（オプション）
        bpy.ops.object.select_all(action='SELECT')
        bpy.ops.object.delete(use_global=False)
        
        # FBXファイルをインポート
        bpy.ops.import_scene.fbx(filepath=filepath)
        
        print(f"FBXファイルが正常に読み込まれました: {filepath}")
        return True
        
    except Exception as e:
        print(f"エラー: FBXファイルの読み込みに失敗しました: {e}")
        return False

# バージョン2: ファイルダイアログを使用したFBX読み込み
class ImportFBXOperator(Operator, ImportHelper):
    """FBXファイルを選択して読み込むオペレータ"""
    bl_idname = "import_scene.fbx_auto"
    bl_label = "FBX Auto Import"
    bl_options = {'REGISTER', 'UNDO'}
    
    # ファイルフィルター
    filename_ext = ".fbx"
    filter_glob: StringProperty(
        default="*.fbx",
        options={'HIDDEN'},
        maxlen=255,
    )
    
    def execute(self, context):
        return self.import_fbx(context, self.filepath)
    
    def import_fbx(self, context, filepath):
        try:
            # シーンをクリア（オプション）
            bpy.ops.object.select_all(action='SELECT')
            bpy.ops.object.delete(use_global=False)
            
            # FBXをインポート
            bpy.ops.import_scene.fbx(filepath=filepath)
            
            self.report({'INFO'}, f"FBXファイルが読み込まれました: {os.path.basename(filepath)}")
            return {'FINISHED'}
            
        except Exception as e:
            self.report({'ERROR'}, f"FBXファイルの読み込みに失敗: {str(e)}")
            return {'CANCELLED'}

# バージョン3: フォルダ内のすべてのFBXファイルを順次読み込み
def load_all_fbx_in_folder(folder_path):
    """
    指定フォルダ内のすべてのFBXファイルを読み込む
    """
    fbx_files = []
    
    # フォルダ内のFBXファイルを検索
    for filename in os.listdir(folder_path):
        if filename.lower().endswith('.fbx'):
            fbx_files.append(os.path.join(folder_path, filename))
    
    if not fbx_files:
        print("指定フォルダにFBXファイルが見つかりません")
        return False
    
    # 各FBXファイルを読み込み
    for fbx_file in fbx_files:
        try:
            # 新しいシーンを作成（複数ファイルを分けて管理する場合）
            # bpy.ops.scene.new(type='NEW')
            
            # または既存シーンをクリア（1つのシーンに全て読み込む場合）
            bpy.ops.object.select_all(action='SELECT')
            bpy.ops.object.delete(use_global=False)
            
            # FBXファイルを読み込み
            bpy.ops.import_scene.fbx(filepath=fbx_file)
            
            print(f"読み込み完了: {os.path.basename(fbx_file)}")
            
        except Exception as e:
            print(f"エラー: {fbx_file} の読み込みに失敗: {e}")
    
    return True

# バージョン4: 高度なインポート設定付きFBX読み込み
def load_fbx_with_settings(filepath, scale=1.0, use_manual_orientation=False, 
                          axis_forward='-Z', axis_up='Y', use_image_search=True):
    """
    詳細設定を指定してFBXファイルを読み込む
    """
    try:
        # 既存オブジェクトを削除
        bpy.ops.object.select_all(action='SELECT')
        bpy.ops.object.delete(use_global=False)
        
        # 詳細設定でFBXをインポート
        bpy.ops.import_scene.fbx(
            filepath=filepath,
            global_scale=scale,
            use_manual_orientation=use_manual_orientation,
            axis_forward=axis_forward,
            axis_up=axis_up,
            use_image_search=use_image_search,
            use_alpha_decals=False,
            decal_offset=0.0
        )
        
        print(f"FBXファイルが設定付きで読み込まれました: {filepath}")
        return True
        
    except Exception as e:
        print(f"エラー: {e}")
        return False

# メニューに追加する関数
def menu_func_import(self, context):
    self.layout.operator(ImportFBXOperator.bl_idname, text="FBX Auto Import")

# 使用例とメイン実行部分
def main():
    """
    使用例 - 以下のどれかのコメントを外して使用してください
    """
    
    # 例1: 特定のFBXファイルを直接読み込み
    # fbx_path = r"C:\path\to\your\file.fbx"  # パスを適切に変更してください
    # load_fbx_direct(fbx_path)
    
    # 例2: フォルダ内の全FBXファイルを読み込み
    # folder_path = r"C:\path\to\your\folder"  # パスを適切に変更してください
    # load_all_fbx_in_folder(folder_path)
    
    # 例3: 設定を指定してFBXを読み込み
    # fbx_path = r"C:\path\to\your\file.fbx"
    # load_fbx_with_settings(fbx_path, scale=0.01, axis_forward='Y', axis_up='Z')
    
    print("FBX自動読み込みスクリプトが準備されました")

# オペレータを登録
def register():
    bpy.utils.register_class(ImportFBXOperator)
    bpy.types.TOPBAR_MT_file_import.append(menu_func_import)

def unregister():
    bpy.utils.unregister_class(ImportFBXOperator)
    bpy.types.TOPBAR_MT_file_import.remove(menu_func_import)

# スクリプトを直接実行した場合
if __name__ == "__main__":
    # オペレータを登録
    register()
    
    # メイン関数を実行
    main()

# ========================================
# 使用方法:
# 
# 1. このスクリプトをBlenderのテキストエディタにコピー＆ペースト
# 2. main()関数内の使用例のコメントを外して、ファイルパスを適切に設定
# 3. Runボタンを押してスクリプトを実行
#
# または
#
# 1. スクリプトを実行してオペレータを登録
# 2. File > Import > FBX Auto Import でファイルダイアログから選択
# ========================================

