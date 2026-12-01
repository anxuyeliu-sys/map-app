-- ========================================
-- Custom Spinning / Pulsing / Rainbow Crosshair
-- ========================================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer

-- 設定
local CONFIG = {
    BaseLength = 12,         -- 線の基本の長さ
    LengthAmplitude = 6,     -- 長さの変化量
    PulseSpeed = 8,          -- 伸び縮みの速さ
    Thickness = 2,           -- 線の太さ
    Gap = 8,                 -- 中央の隙間
    RotationSpeed = 120,     -- 回転速度 (120度/秒 = 3秒で1回転)
    ColorSpeed = 0.3,        -- 虹色の変化スピード
    ShowText = true,         -- 名前を表示するか
    HideMouse = true,        -- マウスカーソルを隠す
}

-- GUI作成
local gui = Instance.new("ScreenGui")
gui.Name = "CustomCrosshair"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = LocalPlayer:WaitForChild("PlayerGui")

-- 中央のコンテナ (回転用)
local container = Instance.new("Frame")
container.AnchorPoint = Vector2.new(0.5, 0.5)
container.Position = UDim2.new(0.5, 0, 0.5, 0)
container.Size = UDim2.fromOffset(100, 100)
container.BackgroundTransparency = 1
container.Parent = gui

-- 線を作る関数
local function createLine(name)
    local line = Instance.new("Frame")
    line.Name = name
    line.AnchorPoint = Vector2.new(0.5, 0.5)
    line.BackgroundColor3 = Color3.new(1, 1, 1)
    line.BorderSizePixel = 0
    line.Parent = container
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(1, 0)
    corner.Parent = line
    return line
end

local topLine    = createLine("Top")
local bottomLine = createLine("Bottom")
local leftLine   = createLine("Left")
local rightLine  = createLine("Right")

-- 下のプレイヤー名テキスト
local textLabel
if CONFIG.ShowText then
    textLabel = Instance.new("TextLabel")
    textLabel.AnchorPoint = Vector2.new(0.5, 0)
    
    -- 位置調整：中央からの「隙間」＋「線の最大の長さ」＋少しの余白
    -- 最大長 = BaseLength + LengthAmplitude = 18
    -- Gap = 8
    -- 合計 = 26 なので、28 くらいに設定すると当たらない
    local maxLength = CONFIG.BaseLength + CONFIG.LengthAmplitude
    textLabel.Position = UDim2.new(0.5, 0, 0.5, CONFIG.Gap + maxLength + 2) 
    
    textLabel.Size = UDim2.fromOffset(300, 24)
    textLabel.BackgroundTransparency = 1
    
    -- 名前の後ろに「.win」を追加
    local pName = LocalPlayer.DisplayName ~= "" and LocalPlayer.DisplayName or LocalPlayer.Name
    textLabel.Text = pName .. ".win"
    
    textLabel.Font = Enum.Font.Arcade
    textLabel.TextSize = 14 -- 少し大きく（12 -> 14）
    textLabel.TextStrokeTransparency = 0.5
    textLabel.TextStrokeColor3 = Color3.new(0, 0, 0)
    textLabel.Parent = gui
end

-- マウスカーソル非表示
if CONFIG.HideMouse then
    UserInputService.MouseIconEnabled = false
end

-- アニメーション用変数
local currentRotation = 0
local elapsedTime = 0

-- 更新ループ
RunService.RenderStepped:Connect(function(dt)
    elapsedTime = elapsedTime + dt
    
    -- 1. 回転
    currentRotation = (currentRotation + (CONFIG.RotationSpeed * dt)) % 360
    container.Rotation = currentRotation
    
    -- 2. 長さの脈動
    local pulse = math.sin(elapsedTime * CONFIG.PulseSpeed)
    local currentLength = CONFIG.BaseLength + (pulse * CONFIG.LengthAmplitude)
    
    local T = CONFIG.Thickness
    local G = CONFIG.Gap
    local L = currentLength
    
    -- サイズと位置の更新
    topLine.Size    = UDim2.fromOffset(T, L)
    topLine.Position = UDim2.new(0.5, 0, 0.5, -(G + L/2))
    
    bottomLine.Size    = UDim2.fromOffset(T, L)
    bottomLine.Position = UDim2.new(0.5, 0, 0.5, (G + L/2))
    
    leftLine.Size    = UDim2.fromOffset(L, T)
    leftLine.Position = UDim2.new(0.5, -(G + L/2), 0.5, 0)
    
    rightLine.Size    = UDim2.fromOffset(L, T)
    rightLine.Position = UDim2.new(0.5, (G + L/2), 0.5, 0)
    
    -- 3. 虹色
    local hue = (elapsedTime * CONFIG.ColorSpeed) % 1
    local rainbowColor = Color3.fromHSV(hue, 1, 1)
    
    topLine.BackgroundColor3 = rainbowColor
    bottomLine.BackgroundColor3 = rainbowColor
    leftLine.BackgroundColor3 = rainbowColor
    rightLine.BackgroundColor3 = rainbowColor
    
    if textLabel then
        textLabel.TextColor3 = rainbowColor
    end
end)
