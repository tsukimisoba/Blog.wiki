### Robloxで「車」を作る基本手順  
戦車よりシンプルな「車」を作ることで、運転・Constraint・Seatの仕組みを練習できます。以下は最小構成の流れです。

---

## 🚗 モデル構成

- **Body（車体）**  
  - メインのPart。Anchored=false。ModelのPrimaryPartに設定。  
- **VehicleSeat**  
  - 運転用。BodyにWeldConstraintで固定。  
- **Wheels（前後4つ）**  
  - CylinderPartで作成。Anchored=false。  
  - BodyにWeldConstraintで固定せず、HingeConstraintで接続。  
- **Attachments**  
  - Bodyに「DriveDir」Attachment（前後方向）  
  - Bodyに「TurnAxis」Attachment（左右旋回軸）

---

## 🔧 Constraintの設定

- **HingeConstraint（車輪用）**  
  - BodyとWheelを接続。  
  - AngularActuatorType=Motorに設定。  
  - MotorMaxTorqueを大きめに（例: 10000）。  
  - 車輪の回転軸を正しく合わせる（Cylinderの回転軸が進行方向に一致するように）。  

- **LinearVelocity（前後移動用）**  
  - Bodyに設置。Attachment=DriveDir。  
  - VectorVelocityで前後速度を制御。  

- **AngularVelocity（旋回用）**  
  - Bodyに設置。Attachment=TurnAxis。  
  - AngularVelocityで左右旋回を制御。  

---

## 📜 サーバースクリプト（運転制御）

```lua
-- Car/ServerControl.lua
local Car = script.Parent
local Body = Car:WaitForChild("Body")
local Seat = Car:WaitForChild("VehicleSeat")
local DriveLV = Body:WaitForChild("LinearVelocity")
local TurnAV = Body:WaitForChild("AngularVelocity")

local MAX_SPEED = 50
local TURN_RATE = math.rad(60)

game:GetService("RunService").Heartbeat:Connect(function()
    local throttle = Seat.Throttle -- -1,0,1
    local steer = Seat.Steer       -- -1,0,1

    -- 前後移動
    DriveLV.VectorVelocity = Vector3.new(0,0,-throttle * MAX_SPEED)

    -- 左右旋回
    TurnAV.AngularVelocity = Vector3.new(0, steer * TURN_RATE, 0)
end)
```

---

## 🎮 操作方法

- **Wキー** → 前進  
- **Sキー** → 後退  
- **A/Dキー** → 左右旋回  
- VehicleSeatに座ると操作可能。  

---

## ✅ 練習ポイント

- 車輪のHingeConstraintの軸向きを正しく合わせること。  
- LinearVelocityとAngularVelocityのAttachmentの方向を確認すること。  
- 車体のMassを適度に確保して、物理が暴れないようにする。  

---

👉 この車を作って動かせるようになれば、戦車の「砲塔回転」や「無限軌道ダミー」を追加するのがぐっと楽になります。  

次は「車輪を見た目だけにして、実際の移動はLinearVelocityで制御する」方法も練習できます。これを試してみますか？
