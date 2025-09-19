--[[
Delta Executor Script: Roube um Brainrot (com GUI)
Feito para Tubers83hacker
--]]

local player = game.Players.LocalPlayer

-- GUI Setup
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "BrainrotScriptGui"
ScreenGui.Parent = player.PlayerGui

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 300, 0, 200)
MainFrame.Position = UDim2.new(0.5, -150, 0.5, -100)
MainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Parent = ScreenGui
MainFrame.Visible = false

local OpenButton = Instance.new("TextButton")
OpenButton.Size = UDim2.new(0, 100, 0, 40)
OpenButton.Position = UDim2.new(0, 10, 0, 10)
OpenButton.Text = "Abrir Script"
OpenButton.Parent = ScreenGui

local CloseButton = Instance.new("TextButton")
CloseButton.Size = UDim2.new(0, 28, 0, 28)
CloseButton.Position = UDim2.new(1, -38, 0, 10)
CloseButton.Text = "X"
CloseButton.Parent = MainFrame

local BtoolsButton = Instance.new("TextButton")
BtoolsButton.Size = UDim2.new(0, 120, 0, 40)
BtoolsButton.Position = UDim2.new(0, 10, 0, 50)
BtoolsButton.Text = "Btools"
BtoolsButton.Parent = MainFrame

local SpawnBrainrotButton = Instance.new("TextButton")
SpawnBrainrotButton.Size = UDim2.new(0, 120, 0, 40)
SpawnBrainrotButton.Position = UDim2.new(0, 10, 0, 100)
SpawnBrainrotButton.Text = "Spawn Brainrot"
SpawnBrainrotButton.Parent = MainFrame

local BrainrotBox = Instance.new("TextBox")
BrainrotBox.Size = UDim2.new(0, 120, 0, 30)
BrainrotBox.Position = UDim2.new(0, 140, 0, 100)
BrainrotBox.PlaceholderText = "Nome do Brainrot"
BrainrotBox.Parent = MainFrame

-- Abrir/Fechar GUI
OpenButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = true
    OpenButton.Visible = false
end)

CloseButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = false
    OpenButton.Visible = true
end)

-- Deletar Script (Remove GUI)
CloseButton.MouseButton2Click:Connect(function()
    ScreenGui:Destroy()
end)

-- Btools
BtoolsButton.MouseButton1Click:Connect(function()
    local function giveBtool(toolName)
        local tool = Instance.new("HopperBin")
        tool.BinType = Enum.BinType.Destroy
        tool.Name = toolName
        tool.Parent = player.Backpack
    end
    giveBtool("Btools")
    
    -- Tornar parte "atravessável" após destruir
    local mouse = player:GetMouse()
    mouse.Button1Down:Connect(function()
        local target = mouse.Target
        if target and target:IsA("BasePart") then
            target.CanCollide = false
            target.Transparency = 0.7
        end
    end)
end)

-- Spawn Brainrot
SpawnBrainrotButton.MouseButton1Click:Connect(function()
    local chosenName = BrainrotBox.Text
    if chosenName == "" then
        warn("Digite um nome de Brainrot!")
        return
    end

    -- Procura por modelo com nome e humanoid
    local brainrotModel = nil
    for _, obj in pairs(game:GetService("Workspace"):GetDescendants()) do
        if obj:IsA("Model") and obj.Name:lower():find(chosenName:lower()) then
            if obj:FindFirstChildWhichIsA("Humanoid") then
                brainrotModel = obj
                break
            end
        end
    end
    if not brainrotModel then
        warn("Brainrot não encontrado!")
        return
    end

    -- Base do jogador
    local myBase = nil
    for _, obj in pairs(game:GetService("Workspace"):GetDescendants()) do
        if obj:IsA("Model") and obj.Name:lower():find(player.Name:lower()) then
            myBase = obj
            break
        end
    end
    if not myBase then
        warn("Base do jogador não encontrada!")
        return
    end

    -- Clona e spawna na base
    local clone = brainrotModel:Clone()
    clone.Parent = game:GetService("Workspace")
    -- Move para posição da base
    local basePart = myBase:FindFirstChildWhichIsA("BasePart")
    if basePart then
        clone:SetPrimaryPartCFrame(basePart.CFrame + Vector3.new(3,5,0))
    end
end)

-- DICA EXTRA: Adicione mais opções no MainFrame como botões e scripts aqui!

-- Mensagem de carregamento
game.StarterGui:SetCore("SendNotification", {
    Title = "Delta Brainrot Script",
    Text = "Feito por Tubers83hacker!",
    Duration = 6
})
