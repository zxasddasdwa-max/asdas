local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")
local Debris = game:GetService("Debris")

local StarterGui = game:GetService("StarterGui")
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

local flingEnabled = false
local Settings = {
    BindKey = "Q",  -- бинд для грабов
    AimTime = 0.085  -- время наведения 
}

local isClicking = false
local aimingConnection = nil
local currentTarget = nil

local function getClosestPlayer()
    local closestPlayer = nil
    local shortestDistance = math.huge

    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
            local distance = (player.Character.HumanoidRootPart.Position - LocalPlayer.Character.HumanoidRootPart.Position).magnitude
            if distance < shortestDistance then
                closestPlayer = player
                shortestDistance = distance
            end
        end
    end

    return closestPlayer
end

local function aimAt(target)
    if aimingConnection or not target or not target.Character or not target.Character:FindFirstChild("HumanoidRootPart") then
        return
    end

    currentTarget = target
    local startTime = tick()
    local startCFrame = Camera.CFrame

    aimingConnection = RunService.RenderStepped:Connect(function()
        if not currentTarget or not currentTarget.Character or not currentTarget.Character:FindFirstChild("HumanoidRootPart") then
            aimingConnection:Disconnect()
            aimingConnection = nil
            currentTarget = nil
            return
        end

        local elapsed = tick() - startTime
        local alpha = math.min(elapsed / Settings.AimTime, 1)

        local targetPosition = currentTarget.Character.HumanoidRootPart.Position
        local aimCFrame = CFrame.new(Camera.CFrame.Position, targetPosition)

        Camera.CFrame = startCFrame:Lerp(aimCFrame, alpha)

        if alpha >= 1 then
            if not isClicking then
                isClicking = true
                mouse1click()
                isClicking = false
            end
            aimingConnection:Disconnect()
            aimingConnection = nil
            currentTarget = nil
        end
    end)
end

UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if input.KeyCode == Enum.KeyCode[Settings.BindKey:upper()] and not gameProcessed then
        local closestPlayer = getClosestPlayer()
        aimAt(closestPlayer)
    end
end)
