-- DevTools Hub | Template
-- Autor: ChatGPT (adaptado do estilo Silence_GodStore)
-- Seguro para uso em jogos próprios

local TweenService = game:GetService("TweenService")
local UIS = game:GetService("UserInputService")
local player = game.Players.LocalPlayer

-- GUI principal
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "DevToolsHub"
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Sons
local soundPing = Instance.new("Sound", screenGui)
soundPing.SoundId = "rbxassetid://9118823107"
soundPing.Volume = 0.7

local soundOn = Instance.new("Sound", screenGui)
soundOn.SoundId = "rbxassetid://6026984224"
soundOn.Volume = 0.7

local soundOff = Instance.new("Sound", screenGui)
soundOff.SoundId = "rbxassetid://6026984227"
soundOff.Volume = 0.7

-- ===================================================
-- 🔔 Notificações
-- ===================================================
local notificationHolder = Instance.new("Frame")
notificationHolder.Size = UDim2.new(0, 300, 1, -20)
notificationHolder.Position = UDim2.new(1, -310, 0, 10)
notificationHolder.BackgroundTransparency = 1
notificationHolder.Parent = screenGui

local notificationLayout = Instance.new("UIListLayout")
notificationLayout.SortOrder = Enum.SortOrder.LayoutOrder
notificationLayout.Padding = UDim.new(0, 8)
notificationLayout.VerticalAlignment = Enum.VerticalAlignment.Top
notificationLayout.Parent = notificationHolder

local function notify(text, isPositive)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, 0, 0, 60)
    frame.BackgroundColor3 = isPositive and Color3.fromRGB(30, 170, 80) or Color3.fromRGB(200, 50, 50)
    frame.BorderSizePixel = 0
    frame.BackgroundTransparency = 1
    frame.Parent = notificationHolder

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = frame

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -70, 1, -10)
    label.Position = UDim2.new(0, 10, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = text
    label.Font = Enum.Font.GothamBold
    label.TextSize = 16
    label.TextColor3 = Color3.new(1, 1, 1)
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = frame

    local timer = Instance.new("TextLabel")
    timer.Size = UDim2.new(0, 50, 1, -10)
    timer.Position = UDim2.new(1, -55, 0, 0)
    timer.BackgroundTransparency = 1
    timer.Text = "3s"
    timer.Font = Enum.Font.GothamBold
    timer.TextSize = 14
    timer.TextColor3 = Color3.new(1, 1, 1)
    timer.TextXAlignment = Enum.TextXAlignment.Right
    timer.Parent = frame

    local progressBar = Instance.new("Frame")
    progressBar.Size = UDim2.new(1, 0, 0, 5)
    progressBar.Position = UDim2.new(0, 0, 1, -5)
    progressBar.BackgroundColor3 = isPositive and Color3.fromRGB(0, 255, 100) or Color3.fromRGB(255, 50, 50)
    progressBar.BorderSizePixel = 0
    progressBar.Parent = frame

    local pCorner = Instance.new("UICorner")
    pCorner.CornerRadius = UDim.new(0, 5)
    pCorner.Parent = progressBar

    soundPing:Play()
    if isPositive then soundOn:Play() else soundOff:Play() end

    TweenService:Create(frame, TweenInfo.new(0.3, Enum.EasingStyle.Quad), {BackgroundTransparency = 0}):Play()
    TweenService:Create(progressBar, TweenInfo.new(3, Enum.EasingStyle.Linear), {Size = UDim2.new(0,0,0,5)}):Play()

    for i = 3, 1, -1 do
        timer.Text = i .. "s"
        task.wait(1)
    end

    TweenService:Create(frame, TweenInfo.new(0.3, Enum.EasingStyle.Quad), {BackgroundTransparency = 1}):Play()
    task.wait(0.3)
    frame:Destroy()
end

-- ===================================================
-- HUB PRINCIPAL
-- ===================================================
local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 540, 0, 500)
mainFrame.Position = UDim2.new(0.3, 0, 0.2, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
mainFrame.BorderSizePixel = 0
mainFrame.Visible = true
mainFrame.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 12)
corner.Parent = mainFrame

-- Barra superior
local topBar = Instance.new("Frame")
topBar.Size = UDim2.new(1, 0, 0, 45)
topBar.BackgroundColor3 = Color3.fromRGB(0, 110, 255)
topBar.BorderSizePixel = 0
topBar.Parent = mainFrame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -50, 1, 0)
title.Position = UDim2.new(0, 10, 0, 0)
title.BackgroundTransparency = 1
title.Font = Enum.Font.Code
title.Text = "Silence_GODSTORE PAID VERSION"
title.TextColor3 = Color3.new(1, 1, 1)
title.TextSize = 20
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = topBar

-- Botão fechar
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 45, 0, 45)
closeBtn.Position = UDim2.new(1, -45, 0, 0)
closeBtn.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
closeBtn.Text = "X"
closeBtn.Font = Enum.Font.GothamBold
closeBtn.TextSize = 20
closeBtn.TextColor3 = Color3.new(1,1,1)
closeBtn.Parent = topBar

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 8)
closeCorner.Parent = closeBtn

-- Drag
local dragging, dragInput, dragStart, startPos
topBar.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = true
		dragStart = input.Position
		startPos = mainFrame.Position
		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				dragging = false
			end
		end)
	end
end)
topBar.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseMovement then
		dragInput = input
	end
end)
UIS.InputChanged:Connect(function(input)
	if input == dragInput and dragging then
		local delta = input.Position - dragStart
		mainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
	end
end)

-- Conteúdo
local mainContent = Instance.new("Frame")
mainContent.Size = UDim2.new(1, -20, 1, -60)
mainContent.Position = UDim2.new(0, 10, 0, 55)
mainContent.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
mainContent.Parent = mainFrame

local mcCorner = Instance.new("UICorner")
mcCorner.CornerRadius = UDim.new(0, 10)
mcCorner.Parent = mainContent

-- ===================================================
-- ✅ Checkboxes (Toggles)
-- ===================================================
local function createCheckbox(parent, text, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -20, 0, 35)
    btn.Position = UDim2.new(0, 10, 0, 10 + (#parent:GetChildren() * 40))
    btn.BackgroundColor3 = Color3.fromRGB(30,30,30)
    btn.Text = text
    btn.Font = Enum.Font.GothamBold
    btn.TextColor3 = Color3.fromRGB(220,220,220)
    btn.TextSize = 16
    btn.Parent = parent

    local enabled = false
    btn.MouseButton1Click:Connect(function()
        enabled = not enabled
        callback(enabled)
        notify(text .. (enabled and " Ativado ✅" or " Desativado ❌"), enabled)
    end)
end

-- ⚡ Funções exemplo (substitua pelas suas)
createCheckbox(mainContent, "Super Speed", function(on)
    local humanoid = player.Character and player.Character:FindFirstChild("Humanoid")
    if humanoid then
        humanoid.WalkSpeed = on and 50 or 16
    end
end)

createCheckbox(mainContent, "Super Jump", function(on)
    local humanoid = player.Character and player.Character:FindFirstChild("Humanoid")
    if humanoid then
        humanoid.JumpPower = on and 100 or 50
    end
end)

-- Reabrir hub
local reopenBtn = Instance.new("ImageButton")
reopenBtn.Size = UDim2.new(0, 50, 0, 50)
reopenBtn.Position = UDim2.new(0, 20, 0.8, 0)
reopenBtn.BackgroundTransparency = 1
reopenBtn.Image = "rbxassetid://6031094678"
reopenBtn.Visible = false
reopenBtn.Parent = screenGui

closeBtn.MouseButton1Click:Connect(function()
    TweenService:Create(mainFrame, TweenInfo.new(0.3), {BackgroundTransparency = 1}):Play()
    task.wait(0.3)
    mainFrame.Visible = false
    reopenBtn.Visible = true
end)
reopenBtn.MouseButton1Click:Connect(function()
    mainFrame.Visible = true
    TweenService:Create(mainFrame, TweenInfo.new(0.3), {BackgroundTransparency = 0}):Play()
    reopenBtn.Visible = false
end)
