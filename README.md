# FlexExility-hub
-- =============================================
-- FLEX HUB v2.5 - Blox Fruits (2026)
-- Autor: Flex + Grok
-- =============================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local VirtualUser = game:GetService("VirtualUser")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local rootPart = character:WaitForChild("HumanoidRootPart")
local humanoid = character:WaitForChild("Humanoid")

getgenv().FlexHub = {
    AutoFarm = false,
    FastAttack = false,
    Magnet = false,
    BringMobs = false,
    FruitESP = false,
    WalkSpeed = 160,
    JumpPower = 60,
    FarmDistance = 10,
    FarmMethod = "Above",
}

-- Anti-AFK
player.Idled:Connect(function()
    VirtualUser:Button2Down(Vector2.new(), Workspace.CurrentCamera.CFrame)
    task.wait(1)
    VirtualUser:Button2Up(Vector2.new(), Workspace.CurrentCamera.CFrame)
end)

player.CharacterAdded:Connect(function(new)
    character = new
    rootPart = new:WaitForChild("HumanoidRootPart")
    humanoid = new:WaitForChild("Humanoid")
end)

-- ==================== GUI ====================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = player:WaitForChild("PlayerGui")

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 460, 0, 680)
MainFrame.Position = UDim2.new(0.5, -230, 0.5, -340)
MainFrame.BackgroundColor3 = Color3.fromRGB(18, 18, 18)
MainFrame.BorderSizePixel = 0
MainFrame.Parent = ScreenGui

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1,0,0,65)
Title.BackgroundColor3 = Color3.fromRGB(0, 110, 255)
Title.Text = "🔥 FLEX HUB v2.5"
Title.TextColor3 = Color3.new(1,1,1)
Title.TextScaled = true
Title.Font = Enum.Font.GothamBold
Title.Parent = MainFrame

local Scrolling = Instance.new("ScrollingFrame")
Scrolling.Size = UDim2.new(1,-20,1,-85)
Scrolling.Position = UDim2.new(0,10,0,75)
Scrolling.BackgroundTransparency = 1
Scrolling.ScrollBarThickness = 8
Scrolling.Parent = MainFrame

local List = Instance.new("UIListLayout")
List.Padding = UDim.new(0,10)
List.Parent = Scrolling

local function Toggle(text, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1,0,0,55)
    btn.BackgroundColor3 = Color3.fromRGB(35,35,35)
    btn.Text = text .. ": OFF"
    btn.TextColor3 = Color3.new(1,1,1)
    btn.TextScaled = true
    btn.Font = Enum.Font.GothamSemibold
    btn.Parent = Scrolling

    local enabled = false
    btn.MouseButton1Click:Connect(function()
        enabled = not enabled
        btn.Text = text .. ": " .. (enabled and "ON" or "OFF")
        btn.BackgroundColor3 = enabled and Color3.fromRGB(0, 170, 0) or Color3.fromRGB(35,35,35)
        callback(enabled)
    end)
end

-- ==================== FUNCIONES PRINCIPALES ====================
local function GetClosest()
    local closest, dist = nil, math.huge
    for _, v in ipairs(Workspace.Enemies:GetChildren()) do
        local hum = v:FindFirstChild("Humanoid")
        local hrp = v:FindFirstChild("HumanoidRootPart")
        if hum and hum.Health > 0 and hrp then
            local d = (hrp.Position - rootPart.Position).Magnitude
            if d < dist and d < 700 then
                dist = d
                closest = v
            end
        end
    end
    return closest
end

-- Auto Farm
local farmConn
Toggle("Auto Farm", function(state)
    getgenv().FlexHub.AutoFarm = state
    if state then
        farmConn = RunService.Heartbeat:Connect(function()
            if not getgenv().FlexHub.AutoFarm then return end
            local mob = GetClosest()
            if mob and mob:FindFirstChild("HumanoidRootPart") then
                local offset = Vector3.new(0, getgenv().FlexHub.FarmDistance, 0)
                if getgenv().FlexHub.FarmMethod == "Behind" then
                    offset = -mob.HumanoidRootPart.CFrame.LookVector * getgenv().FlexHub.FarmDistance
                end
                rootPart.CFrame = mob.HumanoidRootPart.CFrame * CFrame.new(offset)
            end
        end)
    else
        if farmConn then farmConn:Disconnect() end
    end
end)

-- Fast Attack (Más estable)
local attackConn
Toggle("Fast Attack", function(state)
    getgenv().FlexHub.FastAttack = state
    if state then
        attackConn = RunService.Heartbeat:Connect(function()
            if not getgenv().FlexHub.FastAttack then return end
            pcall(function()
                local combat = ReplicatedStorage:FindFirstChild("Modules", true)
                if combat then
                    local controller = require(combat:FindFirstChild("CombatFramework", true)).activeController
                    if controller then
                        controller.timeToNextAttack = 0
                        controller.hitboxMagnitude = 70
                        controller:attack()
                    end
                end
            end)
        end)
    else
        if attackConn then attackConn:Disconnect() end
    end
end)

-- Magnet (Mucho más optimizado)
local magnetConn
Toggle("Magnet Drops", function(state)
    getgenv().FlexHub.Magnet = state
    if state then
        magnetConn = RunService.Heartbeat:Connect(function()
            if not getgenv().FlexHub.Magnet then return end
            for _, v in ipairs(Workspace:GetDescendants()) do
                if (v.Name:find("Beli") or v.Name:find("Exp") or v.Name:find("Fruit") or v.Name == "Handle") and 
                   (v:IsA("Part") or v:IsA("MeshPart")) then
                    if (v.Position - rootPart.Position).Magnitude < 220 then
                        v.CFrame = rootPart.CFrame * CFrame.new(0, 4, 0)
                    end
                end
            end
        end)
    else
        if magnetConn then magnetConn:Disconnect() end
    end
end)

-- Bring Mobs
local bringConn
Toggle("Bring Mobs", function(state)
    getgenv().FlexHub.BringMobs = state
    if state then
        bringConn = RunService.Heartbeat:Connect(function()
            if not getgenv().FlexHub.BringMobs then return end
            for _, enemy in ipairs(Workspace.Enemies:GetChildren()) do
                local hrp = enemy:FindFirstChild("HumanoidRootPart")
                if hrp and enemy.Humanoid.Health > 0 then
                    local dist = (hrp.Position - rootPart.Position).Magnitude
                    if dist < 350 and dist > 20 then
                        hrp.CFrame = rootPart.CFrame * CFrame.new(0, 0, -15)
                    end
                end
            end
        end)
    else
        if bringConn then bringConn:Disconnect() end
    end
end)

-- Fruit ESP
Toggle("Fruit ESP", function(state)
    getgenv().FlexHub.FruitESP = state
    if state then
        task.spawn(function()
            while getgenv().FlexHub.FruitESP do
                task.wait(1.8)
                for _, fruit in ipairs(Workspace:FindFirstChild("Fruits") and Workspace.Fruits:GetChildren() or {}) do
                    if fruit:FindFirstChild("Handle") and not fruit:FindFirstChild("ESP") then
                        local bg = Instance.new("BillboardGui")
                        bg.Name = "ESP"
                        bg.Adornee = fruit.Handle
                        bg.Size = UDim2.new(0, 220, 0, 80)
                        bg.StudsOffset = Vector3.new(0,7,0)
                        bg.AlwaysOnTop = true
                        bg.Parent = fruit

                        local label = Instance.new("TextLabel", bg)
                        label.Size = UDim2.new(1,0,1,0)
                        label.BackgroundTransparency = 1
                        label.Text = "🍎 " .. fruit.Name
                        label.TextColor3 = Color3.fromRGB(255, 70, 70)
                        label.TextScaled = true
                        label.Font = Enum.Font.GothamBold
                    end
                end
            end
        end)
    end
end)

humanoid.WalkSpeed = getgenv().FlexHub.WalkSpeed
humanoid.JumpPower = getgenv().FlexHub.JumpPower

print("✅ FLEX HUB v2.5 CARGADO CORRECTAMENTE")
print("Si sigue fallando, dime exactamente qué error ves.")
