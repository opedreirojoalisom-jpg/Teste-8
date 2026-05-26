-- Criar ScreenGui
local player = game.Players.LocalPlayer
local mouse = player:GetMouse()
local camera = game.Workspace.CurrentCamera

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "AimbotGUI"
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Frame principal com design moderno
local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 320, 0, 480)
mainFrame.Position = UDim2.new(0.5, -160, 0.5, -240)
mainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
mainFrame.BackgroundTransparency = 0.15
mainFrame.BorderSizePixel = 0
mainFrame.ClipsDescendants = true
mainFrame.Parent = screenGui

-- Cantos arredondados
local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 12)
corner.Parent = mainFrame

-- Sombra
local shadow = Instance.new("Frame")
shadow.Size = UDim2.new(1, 10, 1, 10)
shadow.Position = UDim2.new(0, -5, 0, -5)
shadow.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
shadow.BackgroundTransparency = 0.7
shadow.BorderSizePixel = 0
shadow.ZIndex = -1
shadow.Parent = mainFrame

local shadowCorner = Instance.new("UICorner")
shadowCorner.CornerRadius = UDim.new(0, 12)
shadowCorner.Parent = shadow

-- Título da UI
local titleBar = Instance.new("Frame")
titleBar.Size = UDim2.new(1, 0, 0, 40)
titleBar.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
titleBar.BorderSizePixel = 0
titleBar.Parent = mainFrame

local titleCorner = Instance.new("UICorner")
titleCorner.CornerRadius = UDim.new(0, 12)
titleCorner.Parent = titleBar

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 1, 0)
title.BackgroundTransparency = 1
title.Text = "🎯 AIMBOT PRO"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextScaled = true
title.Font = Enum.Font.GothamBold
title.TextXAlignment = Enum.TextXAlignment.Center
title.Parent = titleBar

-- Linha de destaque
local accentLine = Instance.new("Frame")
accentLine.Size = UDim2.new(0.3, 0, 0, 3)
accentLine.Position = UDim2.new(0.35, 0, 1, -3)
accentLine.BackgroundColor3 = Color3.fromRGB(0, 200, 255)
accentLine.BorderSizePixel = 0
accentLine.Parent = titleBar

-- Botão Aimbot com design moderno
local aimbotButton = Instance.new("TextButton")
aimbotButton.Size = UDim2.new(0, 200, 0, 50)
aimbotButton.Position = UDim2.new(0.5, -100, 0.2, 0)
aimbotButton.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
aimbotButton.BackgroundTransparency = 0.2
aimbotButton.Text = "🔴 ATIVAR AIMBOT"
aimbotButton.TextColor3 = Color3.fromRGB(255, 255, 255)
aimbotButton.TextScaled = true
aimbotButton.Font = Enum.Font.GothamBold
aimbotButton.BorderSizePixel = 0
aimbotButton.Parent = mainFrame

local buttonCorner = Instance.new("UICorner")
buttonCorner.CornerRadius = UDim.new(0, 8)
buttonCorner.Parent = aimbotButton

-- Efeito de hover
local buttonHover = Instance.new("UIStroke")
buttonHover.Thickness = 0
buttonHover.Color = Color3.fromRGB(255, 255, 255)
buttonHover.Transparency = 0.5
buttonHover.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
buttonHover.Parent = aimbotButton

-- TextBox para configuração do círculo
local settingsFrame = Instance.new("Frame")
settingsFrame.Size = UDim2.new(0.9, 0, 0.4, 0)
settingsFrame.Position = UDim2.new(0.05, 0, 0.35, 0)
settingsFrame.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
settingsFrame.BackgroundTransparency = 0.3
settingsFrame.BorderSizePixel = 0
settingsFrame.Parent = mainFrame

local settingsCorner = Instance.new("UICorner")
settingsCorner.CornerRadius = UDim.new(0, 8)
settingsCorner.Parent = settingsFrame

local settingsLabel = Instance.new("TextLabel")
settingsLabel.Size = UDim2.new(1, 0, 0, 30)
settingsLabel.Position = UDim2.new(0, 0, 0, 0)
settingsLabel.BackgroundTransparency = 1
settingsLabel.Text = "⚙️ CONFIGURAÇÕES"
settingsLabel.TextColor3 = Color3.fromRGB(200, 200, 255)
settingsLabel.TextScaled = true
settingsLabel.Font = Enum.Font.Gotham
settingsLabel.TextXAlignment = Enum.TextXAlignment.Center
settingsLabel.Parent = settingsFrame

local radiusLabel = Instance.new("TextLabel")
radiusLabel.Size = UDim2.new(0.4, 0, 0, 30)
radiusLabel.Position = UDim2.new(0.05, 0, 0.2, 0)
radiusLabel.BackgroundTransparency = 1
radiusLabel.Text = "Raio do Círculo:"
radiusLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
radiusLabel.TextScaled = false
radiusLabel.Font = Enum.Font.Gotham
radiusLabel.TextXAlignment = Enum.TextXAlignment.Left
radiusLabel.Parent = settingsFrame

local radiusTextBox = Instance.new("TextBox")
radiusTextBox.Size = UDim2.new(0.3, 0, 0, 35)
radiusTextBox.Position = UDim2.new(0.6, 0, 0.18, 0)
radiusTextBox.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
radiusTextBox.Text = "150"
radiusTextBox.TextColor3 = Color3.fromRGB(255, 255, 255)
radiusTextBox.Font = Enum.Font.Gotham
radiusTextBox.TextScaled = true
radiusTextBox.ClearTextOnFocus = false
radiusTextBox.Parent = settingsFrame

local radiusCorner = Instance.new("UICorner")
radiusCorner.CornerRadius = UDim.new(0, 6)
radiusCorner.Parent = radiusTextBox

-- Informação de status
local statusFrame = Instance.new("Frame")
statusFrame.Size = UDim2.new(0.9, 0, 0.15, 0)
statusFrame.Position = UDim2.new(0.05, 0, 0.8, 0)
statusFrame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
statusFrame.BackgroundTransparency = 0.5
statusFrame.BorderSizePixel = 0
statusFrame.Parent = mainFrame

local statusCorner = Instance.new("UICorner")
statusCorner.CornerRadius = UDim.new(0, 6)
statusCorner.Parent = statusFrame

local statusLabel = Instance.new("TextLabel")
statusLabel.Size = UDim2.new(1, 0, 1, 0)
statusLabel.BackgroundTransparency = 1
statusLabel.Text = "⚫ Status: Desativado"
statusLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
statusLabel.TextScaled = true
statusLabel.Font = Enum.Font.Gotham
statusLabel.Parent = statusFrame

-- Variáveis
local aimbotActive = false
local circleRadius = 150
local circleUI = nil
local currentTarget = nil

-- Função para criar o círculo no centro da tela
local function createCircle()
    if circleUI then
        circleUI:Destroy()
        circleUI = nil
    end
    
    local circleContainer = Instance.new("Frame")
    circleContainer.Name = "AimbotCircle"
    circleContainer.Size = UDim2.new(0, circleRadius * 2, 0, circleRadius * 2)
    circleContainer.Position = UDim2.new(0.5, -circleRadius, 0.5, -circleRadius)
    circleContainer.BackgroundTransparency = 1
    circleContainer.Parent = screenGui
    
    local circleFrame = Instance.new("Frame")
    circleFrame.Size = UDim2.new(1, 0, 1, 0)
    circleFrame.BackgroundTransparency = 0.8
    circleFrame.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
    circleFrame.BorderSizePixel = 2
    circleFrame.BorderColor3 = Color3.fromRGB(255, 0, 0)
    circleFrame.Parent = circleContainer
    
    local circleCorner = Instance.new("UICorner")
    circleCorner.CornerRadius = UDim.new(1, 0)
    circleCorner.Parent = circleFrame
    
    -- Efeito pulsante
    local pulseEffect = Instance.new("Frame")
    pulseEffect.Size = UDim2.new(1, 0, 1, 0)
    pulseEffect.BackgroundTransparency = 0.9
    pulseEffect.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
    pulseEffect.BorderSizePixel = 0
    pulseEffect.Parent = circleContainer
    
    local pulseCorner = Instance.new("UICorner")
    pulseCorner.CornerRadius = UDim.new(1, 0)
    pulseCorner.Parent = pulseEffect
    
    local tweenService = game:GetService("TweenService")
    local pulseTween = tweenService:Create(pulseEffect, 
        TweenInfo.new(1, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true),
        {BackgroundTransparency = 0.7, Size = UDim2.new(1.2, 0, 1.2, 0)}
    )
    pulseTween:Play()
    
    -- Mira central
    local crosshair = Instance.new("Frame")
    crosshair.Size = UDim2.new(0, 4, 0, 20)
    crosshair.Position = UDim2.new(0.5, -2, 0.5, -10)
    crosshair.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
    crosshair.BackgroundTransparency = 0.3
    crosshair.BorderSizePixel = 0
    crosshair.Parent = circleContainer
    
    local crosshair2 = Instance.new("Frame")
    crosshair2.Size = UDim2.new(0, 20, 0, 4)
    crosshair2.Position = UDim2.new(0.5, -10, 0.5, -2)
    crosshair2.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
    crosshair2.BackgroundTransparency = 0.3
    crosshair2.BorderSizePixel = 0
    crosshair2.Parent = circleContainer
    
    return circleContainer
end

-- Função para encontrar o alvo mais próximo dentro do círculo
local function findClosestTarget()
    if not aimbotActive then return nil end
    
    local centerScreen = Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y / 2)
    local closestDistance = circleRadius
    local closestPlayer = nil
    
    for _, targetPlayer in ipairs(game.Players:GetPlayers()) do
        if targetPlayer ~= player and targetPlayer.Character and targetPlayer.Character:FindFirstChild("Head") then
            local headPosition = targetPlayer.Character.Head.Position
            local screenPosition, onScreen = camera:WorldToViewportPoint(headPosition)
            
            if onScreen then
                local distance = (Vector2.new(screenPosition.X, screenPosition.Y) - centerScreen).Magnitude
                if distance < closestDistance then
                    closestDistance = distance
                    closestPlayer = targetPlayer
                end
            end
        end
    end
    
    return closestPlayer
end

-- Função para cravar a mira na cabeça
local function aimAtTarget(target)
    if target and target.Character and target.Character:FindFirstChild("Head") then
        local head = target.Character.Head
        camera.CameraType = Enum.CameraType.Scriptable
        
        -- Tween suave para a mira
        local tweenService = game:GetService("TweenService")
        local tweenInfo = TweenInfo.new(0.1, Enum.EasingStyle.Sine, Enum.EasingDirection.Out)
        
        local targetCFrame = CFrame.new(camera.CFrame.Position, head.Position)
        local tween = tweenService:Create(camera, tweenInfo, {CFrame = targetCFrame})
        tween:Play()
        
        currentTarget = target
        statusLabel.Text = "🎯 Status: Mirando em " .. target.Name
        statusLabel.TextColor3 = Color3.fromRGB(0, 255, 100)
    end
end

-- Loop principal
local function aimbotLoop()
    while aimbotActive do
        local target = findClosestTarget()
        if target then
            aimAtTarget(target)
        end
        
        wait(0.05) -- Atualização rápida para mira suave
    end
end

-- Botão aimbot
aimbotButton.MouseButton1Click:Connect(function()
    aimbotActive = not aimbotActive
    
    if aimbotActive then
        aimbotButton.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
        aimbotButton.Text = "🔴 AIMBOT ATIVADO"
        aimbotButton.TextColor3 = Color3.fromRGB(255, 255, 255)
        statusLabel.Text = "🟢 Status: Ativado - Mira ativa"
        statusLabel.TextColor3 = Color3.fromRGB(0, 255, 0)
        buttonHover.Color = Color3.fromRGB(255, 0, 0)
        
        circleUI = createCircle()
        coroutine.wrap(aimbotLoop)()
    else
        aimbotButton.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
        aimbotButton.Text = "🔴 ATIVAR AIMBOT"
        aimbotButton.TextColor3 = Color3.fromRGB(255, 255, 255)
        statusLabel.Text = "⚫ Status: Desativado"
        statusLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
        buttonHover.Color = Color3.fromRGB(255, 255, 255)
        
        if circleUI then
            circleUI:Destroy()
            circleUI = nil
        end
        
        camera.CameraType = Enum.CameraType.Custom
        currentTarget = nil
    end
end)

-- Atualizar raio
radiusTextBox.FocusLost:Connect(function(enterPressed)
    local newRadius = tonumber(radiusTextBox.Text)
    if newRadius and newRadius > 50 and newRadius < 500 then
        circleRadius = newRadius
        if aimbotActive and circleUI then
            circleUI:Destroy()
            circleUI = createCircle()
        end
        statusLabel.Text = "✅ Raio atualizado para: " .. circleRadius
    else
        radiusTextBox.Text = tostring(circleRadius)
        statusLabel.Text = "❌ Raio inválido! Use valores entre 50 e 500"
    end
end)

-- Animação de hover do botão
aimbotButton.MouseEnter:Connect(function()
    local tweenService = game:GetService("TweenService")
    local tween = tweenService:Create(aimbotButton, TweenInfo.new(0.2), {BackgroundTransparency = 0})
    tween:Play()
    buttonHover.Thickness = 2
end)

aimbotButton.MouseLeave:Connect(function()
    local tweenService = game:GetService("TweenService")
    local tween = tweenService:Create(aimbotButton, TweenInfo.new(0.2), {BackgroundTransparency = 0.2})
    tween:Play()
    buttonHover.Thickness = 0
end)

-- UI arrastável
local dragging = false
local dragInput, dragStart, startPos

titleBar.InputBegan:Connect(function(input)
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

titleBar.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement then
        dragInput = input
    end
end)

game:GetService("UserInputService").InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - dragStart
        mainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

print("🎯 Aimbot UI carregada com sucesso!")
