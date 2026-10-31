local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local HttpService = game:GetService("HttpService")
local Camera = Workspace.CurrentCamera

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Usuwanie starego GUI Combatu jeśli istnieje
if playerGui:FindFirstChild("OptimizedCombatHub") then
	playerGui.OptimizedCombatHub:Destroy()
end

-- SYSTEM ZAPISU I ODCZYTU USTAWIEŃ
local fileName = "XenoAdvancedCombatSettings.json"
local combatData = {
	enabled = false,
	aimPart = "Head",
	wallcheck = true,
	fovRadius = 150,
	smoothness = 5,
	horizontalOffset = 0,
	aimKey = "MouseButton2"
}

local function saveConfig()
	if writefile then
		pcall(function()
			writefile(fileName, HttpService:JSONEncode(combatData))
		end)
	end
end

local function loadConfig()
	if readfile and isfile and isfile(fileName) then
		pcall(function()
			local raw = readfile(fileName)
			local decoded = HttpService:JSONDecode(raw)
			for k, v in pairs(decoded) do
				combatData[k] = v
			end
		end)
	end
end

loadConfig()

-- 1. Main ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "OptimizedCombatHub"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

local mainFrame = Instance.new("Frame")
mainFrame.Name = "CombatFrame"
mainFrame.Size = UDim2.new(0, 340, 0, 440)
mainFrame.Position = UDim2.new(0.48, 0, 0.2, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(20, 21, 26)
mainFrame.BorderSizePixel = 0
mainFrame.ClipsDescendants = false
mainFrame.Parent = screenGui

local frameCorner = Instance.new("UICorner")
frameCorner.CornerRadius = UDim.new(0, 12)
frameCorner.Parent = mainFrame

local frameStroke = Instance.new("UIStroke")
frameStroke.Color = Color3.fromRGB(255, 70, 70)
frameStroke.Thickness = 1.5
frameStroke.Parent = mainFrame

-- Top Drag Bar
local topBar = Instance.new("TextButton")
topBar.Size = UDim2.new(1, 0, 0, 40)
topBar.BackgroundTransparency = 1
topBar.Text = ""
topBar.AutoButtonColor = false
topBar.Parent = mainFrame

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -50, 1, 0)
titleLabel.Position = UDim2.new(0, 15, 0, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "XENO HUB x Crim | Advanced Combat"
titleLabel.TextColor3 = Color3.fromRGB(255, 100, 100)
titleLabel.TextSize = 14
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Parent = topBar

-- PRZYCISK X W PRAWYM GÓRNYM ROGU
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 26, 0, 26)
closeBtn.Position = UDim2.new(1, -31, 0, 7)
closeBtn.BackgroundColor3 = Color3.fromRGB(35, 38, 48)
closeBtn.Text = "X"
closeBtn.TextColor3 = Color3.fromRGB(200, 200, 200)
closeBtn.TextSize = 13
closeBtn.Font = Enum.Font.GothamBold
closeBtn.Parent = mainFrame

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 6)
closeCorner.Parent = closeBtn

closeBtn.MouseButton1Click:Connect(function()
	screenGui:Destroy()
end)

-- WŁĄCZANIE I WYŁĄCZANIE MENU POD PRAWYM CTRL
UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if input.KeyCode == Enum.KeyCode.RightControl then
		mainFrame.Visible = not mainFrame.Visible
	end
end)

-- Dragging Logic
local dragging, dragInput, dragStart, startPos
topBar.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = input.Position
		startPos = mainFrame.Position
	end
end)
topBar.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
		dragInput = input
	end
end)
UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = false
	end
end)
RunService.RenderStepped:Connect(function()
	if dragging and dragInput then
		local delta = dragInput.Position - dragStart
		mainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
	end
end)

-- FUNKCJE POMOCNICZE UI
local function createToggleRow(parent, textStr, posY, defaultState, activeColor)
	local row = Instance.new("Frame")
	row.Size = UDim2.new(1, -10, 0, 35)
	row.Position = UDim2.new(0, 5, 0, posY)
	row.BackgroundColor3 = Color3.fromRGB(26, 28, 36)
	row.BorderSizePixel = 0
	row.Parent = parent

	local rCorner = Instance.new("UICorner")
	rCorner.CornerRadius = UDim.new(0, 8)
	rCorner.Parent = row

	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(0.65, 0, 1, 0)
	label.Position = UDim2.new(0, 10, 0, 0)
	label.BackgroundTransparency = 1
	label.Text = textStr
	label.TextColor3 = Color3.fromRGB(230, 230, 240)
	label.TextSize = 11
	label.Font = Enum.Font.GothamMedium
	label.TextXAlignment = Enum.TextXAlignment.Left
	label.Parent = row

	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(0, 42, 0, 22)
	btn.Position = UDim2.new(1, -50, 0.5, -11)
	btn.BackgroundColor3 = defaultState and activeColor or Color3.fromRGB(50, 55, 65)
	btn.AutoButtonColor = false
	btn.Text = ""
	btn.Parent = row

	local bCorner = Instance.new("UICorner")
	bCorner.CornerRadius = UDim.new(1, 0)
	bCorner.Parent = btn

	local circle = Instance.new("Frame")
	circle.Size = UDim2.new(0, 16, 0, 16)
	circle.Position = defaultState and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)
	circle.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	circle.BorderSizePixel = 0
	circle.Parent = btn

	local cCorner = Instance.new("UICorner")
	cCorner.CornerRadius = UDim.new(1, 0)
	cCorner.Parent = circle

	return btn, circle
end

local function createSliderRow(parent, posY, defaultVal, minVal, maxVal, titlePrefix, colorAccent, callback)
	local row = Instance.new("Frame")
	row.Size = UDim2.new(1, -10, 0, 40)
	row.Position = UDim2.new(0, 5, 0, posY)
	row.BackgroundColor3 = Color3.fromRGB(26, 28, 36)
	row.BorderSizePixel = 0
	row.Parent = parent

	local rCorner = Instance.new("UICorner")
	rCorner.CornerRadius = UDim.new(0, 8)
	rCorner.Parent = row

	local title = Instance.new("TextLabel")
	title.Size = UDim2.new(1, -20, 0, 16)
	title.Position = UDim2.new(0, 10, 0, 3)
	title.BackgroundTransparency = 1
	title.Text = titlePrefix .. ": " .. tostring(defaultVal)
	title.TextColor3 = Color3.fromRGB(180, 180, 190)
	title.TextSize = 10
	title.Font = Enum.Font.GothamMedium
	title.TextXAlignment = Enum.TextXAlignment.Left
	title.Parent = row

	local sliderBg = Instance.new("Frame")
	sliderBg.Size = UDim2.new(1, -20, 0, 5)
	sliderBg.Position = UDim2.new(0, 10, 0, 26)
	sliderBg.BackgroundColor3 = Color3.fromRGB(45, 48, 60)
	sliderBg.BorderSizePixel = 0
	sliderBg.Parent = row

	local sBgCorner = Instance.new("UICorner")
	sBgCorner.CornerRadius = UDim.new(1, 0)
	sBgCorner.Parent = sliderBg

	local sliderFill = Instance.new("Frame")
	local initAlpha = math.clamp((defaultVal - minVal) / (maxVal - minVal), 0, 1)
	sliderFill.Size = UDim2.new(initAlpha, 0, 1, 0)
	sliderFill.BackgroundColor3 = colorAccent
	sliderFill.BorderSizePixel = 0
	sliderFill.Parent = sliderBg

	local sFillCorner = Instance.new("UICorner")
	sFillCorner.CornerRadius = UDim.new(1, 0)
	sFillCorner.Parent = sliderFill

	local isSliding = false
	local function updateSlider(input)
		local pos = math.clamp((input.Position.X - sliderBg.AbsolutePosition.X) / sliderBg.AbsoluteSize.X, 0, 1)
		sliderFill.Size = UDim2.new(pos, 0, 1, 0)
		local currentVal = math.floor(minVal + (maxVal - minVal) * pos + 0.5)
		title.Text = titlePrefix .. ": " .. tostring(currentVal)
		callback(currentVal)
	end

	sliderBg.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			isSliding = true
			updateSlider(input)
		end
	end)

	UserInputService.InputChanged:Connect(function(input)
		if isSliding and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			updateSlider(input)
		end
	end)

	UserInputService.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			isSliding = false
		end
	end)
end

-- 2. ELEMENTY INTERFEJSU
local redColor = Color3.fromRGB(255, 70, 70)

-- Aimbot Enabled Toggle
local enableBtn, enableCircle = createToggleRow(mainFrame, "Aimbot Enabled", 45, combatData.enabled, redColor)
enableBtn.MouseButton1Click:Connect(function()
	combatData.enabled = not combatData.enabled
	saveConfig()
	TweenService:Create(enableCircle, TweenInfo.new(0.2), {Position = combatData.enabled and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)}):Play()
	TweenService:Create(enableBtn, TweenInfo.new(0.2), {BackgroundColor3 = combatData.enabled and redColor or Color3.fromRGB(50, 55, 65)}):Play()
end)

-- Aim Part Dropdown
local aimPartBtn = Instance.new("TextButton")
aimPartBtn.Size = UDim2.new(1, -10, 0, 35)
aimPartBtn.Position = UDim2.new(0, 5, 0, 85)
aimPartBtn.BackgroundColor3 = Color3.fromRGB(26, 28, 36)
aimPartBtn.BorderSizePixel = 0
aimPartBtn.Text = ""
aimPartBtn.AutoButtonColor = false
aimPartBtn.Parent = mainFrame

local apCorner = Instance.new("UICorner")
apCorner.CornerRadius = UDim.new(0, 8)
apCorner.Parent = aimPartBtn

local apLabel = Instance.new("TextLabel")
apLabel.Size = UDim2.new(1, -15, 1, 0)
apLabel.Position = UDim2.new(0, 10, 0, 0)
apLabel.BackgroundTransparency = 1
apLabel.Text = "Aim Part: " .. combatData.aimPart .. " ▼"
apLabel.TextColor3 = Color3.fromRGB(230, 230, 240)
apLabel.TextSize = 11
apLabel.Font = Enum.Font.GothamMedium
apLabel.TextXAlignment = Enum.TextXAlignment.Left
apLabel.Parent = aimPartBtn

local aimDropdownList = Instance.new("Frame")
aimDropdownList.Size = UDim2.new(1, 0, 0, 70)
aimDropdownList.Position = UDim2.new(0, 0, 0, 38)
aimDropdownList.BackgroundColor3 = Color3.fromRGB(22, 24, 30)
aimDropdownList.BorderSizePixel = 0
aimDropdownList.Visible = false
aimDropdownList.ZIndex = 5
aimDropdownList.Parent = aimPartBtn

local adlCorner = Instance.new("UICorner")
adlCorner.CornerRadius = UDim.new(0, 8)
adlCorner.Parent = aimDropdownList

local headOption = Instance.new("TextButton")
headOption.Size = UDim2.new(1, 0, 0, 35)
headOption.BackgroundTransparency = 1
headOption.Text = "  Head"
headOption.TextColor3 = Color3.fromRGB(255, 100, 100)
headOption.TextSize = 11
headOption.Font = Enum.Font.GothamBold
headOption.TextXAlignment = Enum.TextXAlignment.Left
headOption.ZIndex = 6
headOption.Parent = aimDropdownList

local torsoOption = Instance.new("TextButton")
torsoOption.Size = UDim2.new(1, 0, 0, 35)
torsoOption.Position = UDim2.new(0, 0, 0, 35)
torsoOption.BackgroundTransparency = 1
torsoOption.Text = "  Torso"
torsoOption.TextColor3 = Color3.fromRGB(255, 100, 100)
torsoOption.TextSize = 11
torsoOption.Font = Enum.Font.GothamBold
torsoOption.TextXAlignment = Enum.TextXAlignment.Left
torsoOption.ZIndex = 6
torsoOption.Parent = aimDropdownList

aimPartBtn.MouseButton1Click:Connect(function()
	aimDropdownList.Visible = not aimDropdownList.Visible
end)

headOption.MouseButton1Click:Connect(function()
	combatData.aimPart = "Head"
	apLabel.Text = "Aim Part: Head ▼"
	aimDropdownList.Visible = false
	saveConfig()
end)

torsoOption.MouseButton1Click:Connect(function()
	combatData.aimPart = "Torso"
	apLabel.Text = "Aim Part: Torso ▼"
	aimDropdownList.Visible = false
	saveConfig()
end)

-- Wallcheck Toggle
local wallBtn, wallCircle = createToggleRow(mainFrame, "Wallcheck", 125, combatData.wallcheck, redColor)
wallBtn.MouseButton1Click:Connect(function()
	combatData.wallcheck = not combatData.wallcheck
	saveConfig()
	TweenService:Create(wallCircle, TweenInfo.new(0.2), {Position = combatData.wallcheck and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)}):Play()
	TweenService:Create(wallBtn, TweenInfo.new(0.2), {BackgroundColor3 = combatData.wallcheck and redColor or Color3.fromRGB(50, 55, 65)}):Play()
end)

-- FOV Radius Slider
createSliderRow(mainFrame, 165, combatData.fovRadius, 50, 500, "FOV Radius", redColor, function(newVal)
	combatData.fovRadius = newVal
	saveConfig()
end)

-- Smoothness Slider
createSliderRow(mainFrame, 210, combatData.smoothness, 1, 10, "Smoothness (Speed)", redColor, function(newVal)
	combatData.smoothness = newVal
	saveConfig()
end)

-- Horizontal Offset Slider
createSliderRow(mainFrame, 255, combatData.horizontalOffset, -5, 5, "Horizontal Offset (Left/Right)", redColor, function(newVal)
	combatData.horizontalOffset = newVal
	saveConfig()
end)

-- Aim Key Binding Input Button
local keyRow = Instance.new("Frame")
keyRow.Size = UDim2.new(1, -10, 0, 35)
keyRow.Position = UDim2.new(0, 5, 0, 300)
keyRow.BackgroundColor3 = Color3.fromRGB(26, 28, 36)
keyRow.BorderSizePixel = 0
keyRow.Parent = mainFrame

local krCorner = Instance.new("UICorner")
krCorner.CornerRadius = UDim.new(0, 8)
krCorner.Parent = keyRow

local keyLabel = Instance.new("TextLabel")
keyLabel.Size = UDim2.new(0.5, 0, 1, 0)
keyLabel.Position = UDim2.new(0, 10, 0, 0)
keyLabel.BackgroundTransparency = 1
keyLabel.Text = "Aim Key"
keyLabel.TextColor3 = Color3.fromRGB(230, 230, 240)
keyLabel.TextSize = 11
keyLabel.Font = Enum.Font.GothamMedium
keyLabel.TextXAlignment = Enum.TextXAlignment.Left
keyLabel.Parent = keyRow

local keyBindBtn = Instance.new("TextButton")
keyBindBtn.Size = UDim2.new(0, 100, 0, 24)
keyBindBtn.Position = UDim2.new(1, -108, 0.5, -12)
keyBindBtn.BackgroundColor3 = Color3.fromRGB(45, 48, 60)
keyBindBtn.Text = combatData.aimKey
keyBindBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
keyBindBtn.TextSize = 11
keyBindBtn.Font = Enum.Font.GothamBold
keyBindBtn.Parent = keyRow

local kbCorner = Instance.new("UICorner")
kbCorner.CornerRadius = UDim.new(0, 6)
kbCorner.Parent = keyBindBtn

local listeningForKey = false
keyBindBtn.MouseButton1Click:Connect(function()
	listeningForKey = true
	keyBindBtn.Text = "Press Key..."
end)

UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if listeningForKey then
		if input.UserInputType == Enum.UserInputType.Keyboard then
			combatData.aimKey = input.KeyCode.Name
			keyBindBtn.Text = combatData.aimKey
			listeningForKey = false
			saveConfig()
		elseif input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.MouseButton2 or input.UserInputType == Enum.UserInputType.MouseButton3 then
			combatData.aimKey = input.UserInputType.Name
			keyBindBtn.Text = combatData.aimKey
			listeningForKey = false
			saveConfig()
		end
	end
end)

-- Rysowanie kółka FOV
local fovCircle = Drawing.new("Circle")
fovCircle.Visible = true
fovCircle.Transparency = 0.7
fovCircle.Color = Color3.fromRGB(255, 70, 70)
fovCircle.Thickness = 1.5
fovCircle.Filled = false

local function isAimKeyPressed()
	if combatData.aimKey == "MouseButton2" then
		return UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)
	elseif combatData.aimKey == "MouseButton1" then
		return UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton1)
	elseif combatData.aimKey == "MouseButton3" then
		return UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton3)
	else
		local success, keyCode = pcall(function()
			return Enum.KeyCode[combatData.aimKey]
		end)
		if success and keyCode then
			return UserInputService:IsKeyDown(keyCode)
		end
	end
	return false
end

-- ZOPTIMALIZOWANA PĘTLA CELOWANIA (BEZ LAGÓW)
local frameCounter = 0

local function getClosestTarget()
	local closestTarget = nil
	local shortestDist = combatData.fovRadius
	local mousePos = UserInputService:GetMouseLocation()

	local charFolder = Workspace:FindFirstChild("Characters")
	if not charFolder then return nil end

	for _, charModel in pairs(charFolder:GetChildren()) do
		if charModel:IsA("Model") and charModel ~= player.Character then
			local targetPart = charModel:FindFirstChild(combatData.aimPart) or charModel:FindFirstChild("Head") or charModel:FindFirstChild("Torso")
			if targetPart then
				local screenPos, onScreen = Camera:WorldToViewportPoint(targetPart.Position)
				if onScreen then
					local distToMouse = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude
					if distToMouse < shortestDist then
						if combatData.wallcheck then
							local origin = Camera.CFrame.Position
							local raycastParams = RaycastParams.new()
							raycastParams.FilterType = Enum.RaycastFilterType.Blacklist
							raycastParams.FilterDescendantsInstances = {player.Character, charModel}
							local result = Workspace:Raycast(origin, targetPart.Position - origin, raycastParams)
							if not result then
								shortestDist = distToMouse
								closestTarget = targetPart
							end
						else
							shortestDist = distToMouse
							closestTarget = targetPart
						end
					end
				end
			end
		end
	end
	return closestTarget
end

RunService.RenderStepped:Connect(function()
	frameCounter = frameCounter + 1
	
	-- Aktualizacja kółka FOV tylko gdy okno jest widoczne
	local isVisible = combatData.enabled and mainFrame.Visible
	fovCircle.Visible = isVisible
	
	if isVisible then
		local mousePos = UserInputService:GetMouseLocation()
		fovCircle.Position = mousePos
		fovCircle.Radius = combatData.fovRadius

		if isAimKeyPressed() then
			local target = getClosestTarget()
			if target then
				local rightVector = Camera.CFrame.RightVector
				local offsetPos = target.Position + (rightVector * combatData.horizontalOffset)
				local targetCFrame = CFrame.new(Camera.CFrame.Position, offsetPos)
				
				local alpha = math.clamp(combatData.smoothness / 10, 0.05, 1)
				Camera.CFrame = Camera.CFrame:Lerp(targetCFrame, alpha)
			end
		end
	end
end)

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local HttpService = game:GetService("HttpService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Usuwanie starego GUI jeśli istnieje
if playerGui:FindFirstChild("ToggleHub1250") then
	playerGui.ToggleHub1250:Destroy()
end

-- SYSTEM ZAPISU I ODCZYTU USTAWIEŃ
local fileName = "XenoShopzHubSettings.json"
local settingsData = {
	safeEsp = false,
	safeInfo = false,
	safeDist = 1250,
	playerEsp = false,
	playerInfo = false,
	playerHp = false,
	playerDist = 1250,
	shopEsp = false,
	shopRestock = false,
	shopDist = 1250
}

local function saveConfig()
	if writefile then
		pcall(function()
			writefile(fileName, HttpService:JSONEncode(settingsData))
		end)
	end
end

local function loadConfig()
	if readfile and isfile and isfile(fileName) then
		pcall(function()
			local raw = readfile(fileName)
			local decoded = HttpService:JSONDecode(raw)
			for k, v in pairs(decoded) do
				settingsData[k] = v
			end
		end)
	end
end

loadConfig()

-- 1. Main ScreenGui
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "ToggleHub1250"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 340, 0, 360)
mainFrame.Position = UDim2.new(0.7, 0, 0.2, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(20, 21, 26)
mainFrame.BorderSizePixel = 0
mainFrame.ClipsDescendants = false
mainFrame.Parent = screenGui

local frameCorner = Instance.new("UICorner")
frameCorner.CornerRadius = UDim.new(0, 12)
frameCorner.Parent = mainFrame

local frameStroke = Instance.new("UIStroke")
frameStroke.Color = Color3.fromRGB(50, 55, 70)
frameStroke.Thickness = 1.5
frameStroke.Parent = mainFrame

-- Top Drag Bar
local topBar = Instance.new("TextButton")
topBar.Size = UDim2.new(1, 0, 0, 40)
topBar.BackgroundTransparency = 1
topBar.Text = ""
topBar.AutoButtonColor = false
topBar.Parent = mainFrame

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -50, 1, 0)
titleLabel.Position = UDim2.new(0, 15, 0, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "XENO HUB x Crim | Visuals"
titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
titleLabel.TextSize = 15
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Parent = topBar

-- PRZYCISK X W PRAWYM GÓRNYM ROGU
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 26, 0, 26)
closeBtn.Position = UDim2.new(1, -31, 0, 7)
closeBtn.BackgroundColor3 = Color3.fromRGB(35, 38, 48)
closeBtn.Text = "X"
closeBtn.TextColor3 = Color3.fromRGB(200, 200, 200)
closeBtn.TextSize = 13
closeBtn.Font = Enum.Font.GothamBold
closeBtn.Parent = mainFrame

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 6)
closeCorner.Parent = closeBtn

closeBtn.MouseButton1Click:Connect(function()
	screenGui:Destroy()
end)

-- SKÓRKI / WŁĄCZANIE I WYŁĄCZANIE MENU POD PRAWYM CTRL
UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if input.KeyCode == Enum.KeyCode.RightControl then
		mainFrame.Visible = not mainFrame.Visible
	end
end)

-- Dragging Logic
local dragging, dragInput, dragStart, startPos
topBar.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = input.Position
		startPos = mainFrame.Position
	end
end)
topBar.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
		dragInput = input
	end
end)
UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = false
	end
end)
RunService.RenderStepped:Connect(function()
	if dragging and dragInput then
		local delta = dragInput.Position - dragStart
		mainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
	end
end)

-- 2. DROPDOWN MENU SYSTEM
local categoryBtn = Instance.new("TextButton")
categoryBtn.Size = UDim2.new(1, -20, 0, 35)
categoryBtn.Position = UDim2.new(0, 10, 0, 45)
categoryBtn.BackgroundColor3 = Color3.fromRGB(28, 30, 38)
categoryBtn.BorderSizePixel = 0
categoryBtn.Text = ""
categoryBtn.AutoButtonColor = false
categoryBtn.Parent = mainFrame

local catCorner = Instance.new("UICorner")
catCorner.CornerRadius = UDim.new(0, 8)
catCorner.Parent = categoryBtn

local catLabel = Instance.new("TextLabel")
catLabel.Size = UDim2.new(1, -30, 1, 0)
catLabel.Position = UDim2.new(0, 12, 0, 0)
catLabel.BackgroundTransparency = 1
catLabel.Text = "Category: Visuals ➔ Safes ▼"
catLabel.TextColor3 = Color3.fromRGB(0, 230, 118)
catLabel.TextSize = 12
catLabel.Font = Enum.Font.GothamMedium
catLabel.TextXAlignment = Enum.TextXAlignment.Left
catLabel.Parent = categoryBtn

local dropdownList = Instance.new("Frame")
dropdownList.Size = UDim2.new(1, -20, 0, 110)
dropdownList.Position = UDim2.new(0, 10, 0, 85)
dropdownList.BackgroundColor3 = Color3.fromRGB(24, 26, 34)
dropdownList.BorderSizePixel = 0
dropdownList.Visible = false
dropdownList.ZIndex = 10
dropdownList.Parent = mainFrame

local dlCorner = Instance.new("UICorner")
dlCorner.CornerRadius = UDim.new(0, 8)
dlCorner.Parent = dropdownList

local safesOption = Instance.new("TextButton")
safesOption.Size = UDim2.new(1, 0, 0, 35)
safesOption.BackgroundTransparency = 1
safesOption.Text = "  ▶ Safes Visuals"
safesOption.TextColor3 = Color3.fromRGB(0, 230, 118)
safesOption.TextSize = 12
safesOption.Font = Enum.Font.GothamBold
safesOption.TextXAlignment = Enum.TextXAlignment.Left
safesOption.ZIndex = 11
safesOption.Parent = dropdownList

local playersOption = Instance.new("TextButton")
playersOption.Size = UDim2.new(1, 0, 0, 35)
playersOption.Position = UDim2.new(0, 0, 0, 36)
playersOption.BackgroundTransparency = 1
playersOption.Text = "  ▶ Players Visuals"
playersOption.TextColor3 = Color3.fromRGB(180, 140, 255)
playersOption.TextSize = 12
playersOption.Font = Enum.Font.GothamBold
playersOption.TextXAlignment = Enum.TextXAlignment.Left
playersOption.ZIndex = 11
playersOption.Parent = dropdownList

local shopzOption = Instance.new("TextButton")
shopzOption.Size = UDim2.new(1, 0, 0, 35)
shopzOption.Position = UDim2.new(0, 0, 0, 72)
shopzOption.BackgroundTransparency = 1
shopzOption.Text = "  ▶ Shopz (Dealers & Armory)"
shopzOption.TextColor3 = Color3.fromRGB(255, 170, 50)
shopzOption.TextSize = 12
shopzOption.Font = Enum.Font.GothamBold
shopzOption.TextXAlignment = Enum.TextXAlignment.Left
shopzOption.ZIndex = 11
shopzOption.Parent = dropdownList

local safesContainer = Instance.new("Frame")
safesContainer.Size = UDim2.new(1, -10, 1, -90)
safesContainer.Position = UDim2.new(0, 5, 0, 85)
safesContainer.BackgroundTransparency = 1
safesContainer.Visible = true
safesContainer.Parent = mainFrame

local playersContainer = Instance.new("Frame")
playersContainer.Size = UDim2.new(1, -10, 1, -90)
playersContainer.Position = UDim2.new(0, 5, 0, 85)
playersContainer.BackgroundTransparency = 1
playersContainer.Visible = false
playersContainer.Parent = mainFrame

local shopzContainer = Instance.new("Frame")
shopzContainer.Size = UDim2.new(1, -10, 1, -90)
shopzContainer.Position = UDim2.new(0, 5, 0, 85)
shopzContainer.BackgroundTransparency = 1
shopzContainer.Visible = false
shopzContainer.Parent = mainFrame

categoryBtn.MouseButton1Click:Connect(function()
	dropdownList.Visible = not dropdownList.Visible
end)

safesOption.MouseButton1Click:Connect(function()
	catLabel.Text = "Category: Visuals ➔ Safes ▼"
	catLabel.TextColor3 = Color3.fromRGB(0, 230, 118)
	dropdownList.Visible = false
	safesContainer.Visible = true
	playersContainer.Visible = false
	shopzContainer.Visible = false
end)

playersOption.MouseButton1Click:Connect(function()
	catLabel.Text = "Category: Visuals ➔ Players ▼"
	catLabel.TextColor3 = Color3.fromRGB(180, 140, 255)
	dropdownList.Visible = false
	safesContainer.Visible = false
	playersContainer.Visible = true
	shopzContainer.Visible = false
end)

shopzOption.MouseButton1Click:Connect(function()
	catLabel.Text = "Category: Visuals ➔ Shopz ▼"
	catLabel.TextColor3 = Color3.fromRGB(255, 170, 50)
	dropdownList.Visible = false
	safesContainer.Visible = false
	playersContainer.Visible = false
	shopzContainer.Visible = true
end)

local function createToggleRow(parent, textStr, posY, defaultState, activeColor)
	local row = Instance.new("Frame")
	row.Size = UDim2.new(1, -10, 0, 35)
	row.Position = UDim2.new(0, 5, 0, posY)
	row.BackgroundColor3 = Color3.fromRGB(26, 28, 36)
	row.BorderSizePixel = 0
	row.Parent = parent

	local rCorner = Instance.new("UICorner")
	rCorner.CornerRadius = UDim.new(0, 8)
	rCorner.Parent = row

	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(0.65, 0, 1, 0)
	label.Position = UDim2.new(0, 10, 0, 0)
	label.BackgroundTransparency = 1
	label.Text = textStr
	label.TextColor3 = Color3.fromRGB(230, 230, 240)
	label.TextSize = 11
	label.Font = Enum.Font.GothamMedium
	label.TextXAlignment = Enum.TextXAlignment.Left
	label.Parent = row

	local btn = Instance.new("TextButton")
	btn.Size = UDim2.new(0, 42, 0, 22)
	btn.Position = UDim2.new(1, -50, 0.5, -11)
	btn.BackgroundColor3 = defaultState and activeColor or Color3.fromRGB(50, 55, 65)
	btn.AutoButtonColor = false
	btn.Text = ""
	btn.Parent = row

	local bCorner = Instance.new("UICorner")
	bCorner.CornerRadius = UDim.new(1, 0)
	bCorner.Parent = btn

	local circle = Instance.new("Frame")
	circle.Size = UDim2.new(0, 16, 0, 16)
	circle.Position = defaultState and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)
	circle.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	circle.BorderSizePixel = 0
	circle.Parent = btn

	local cCorner = Instance.new("UICorner")
	cCorner.CornerRadius = UDim.new(1, 0)
	cCorner.Parent = circle

	return btn, circle
end

local function createSliderRow(parent, posY, defaultVal, colorAccent, callback)
	local row = Instance.new("Frame")
	row.Size = UDim2.new(1, -10, 0, 40)
	row.Position = UDim2.new(0, 5, 0, posY)
	row.BackgroundColor3 = Color3.fromRGB(26, 28, 36)
	row.BorderSizePixel = 0
	row.Parent = parent

	local rCorner = Instance.new("UICorner")
	rCorner.CornerRadius = UDim.new(0, 8)
	rCorner.Parent = row

	local title = Instance.new("TextLabel")
	title.Size = UDim2.new(1, -20, 0, 16)
	title.Position = UDim2.new(0, 10, 0, 3)
	title.BackgroundTransparency = 1
	title.Text = "Max Distance: " .. tostring(defaultVal) .. " Studs"
	title.TextColor3 = Color3.fromRGB(180, 180, 190)
	title.TextSize = 10
	title.Font = Enum.Font.GothamMedium
	title.TextXAlignment = Enum.TextXAlignment.Left
	title.Parent = row

	local sliderBg = Instance.new("Frame")
	sliderBg.Size = UDim2.new(1, -20, 0, 5)
	sliderBg.Position = UDim2.new(0, 10, 0, 26)
	sliderBg.BackgroundColor3 = Color3.fromRGB(45, 48, 60)
	sliderBg.BorderSizePixel = 0
	sliderBg.Parent = row

	local sBgCorner = Instance.new("UICorner")
	sBgCorner.CornerRadius = UDim.new(1, 0)
	sBgCorner.Parent = sliderBg

	local sliderFill = Instance.new("Frame")
	local minVal, maxVal = 5, 1250
	local initAlpha = math.clamp((defaultVal - minVal) / (maxVal - minVal), 0, 1)
	sliderFill.Size = UDim2.new(initAlpha, 0, 1, 0)
	sliderFill.BackgroundColor3 = colorAccent
	sliderFill.BorderSizePixel = 0
	sliderFill.Parent = sliderBg

	local sFillCorner = Instance.new("UICorner")
	sFillCorner.CornerRadius = UDim.new(1, 0)
	sFillCorner.Parent = sliderFill

	local isSliding = false
	local function updateSlider(input)
		local pos = math.clamp((input.Position.X - sliderBg.AbsolutePosition.X) / sliderBg.AbsoluteSize.X, 0, 1)
		sliderFill.Size = UDim2.new(pos, 0, 1, 0)
		local currentVal = math.floor(minVal + (maxVal - minVal) * pos)
		title.Text = "Max Distance: " .. tostring(currentVal) .. " Studs"
		callback(currentVal)
	end

	sliderBg.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			isSliding = true
			updateSlider(input)
		end
	end)

	UserInputService.InputChanged:Connect(function(input)
		if isSliding and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			updateSlider(input)
		end
	end)

	UserInputService.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			isSliding = false
		end
	end)
end

----------------------------------------------------
-- 3. SAFES SECTION
----------------------------------------------------
local greenColor = Color3.fromRGB(0, 230, 118)
local safeEspBtn, safeEspCircle = createToggleRow(safesContainer, "Safes ESP (Highlight)", 5, settingsData.safeEsp, greenColor)
local safeInfoBtn, safeInfoCircle = createToggleRow(safesContainer, "View Info (Text Above)", 45, settingsData.safeInfo, greenColor)

createSliderRow(safesContainer, 85, settingsData.safeDist, greenColor, function(newVal)
	settingsData.safeDist = newVal
	saveConfig()
end)

local safeHighlights = {}
local safeBillboardGuis = {}

safeEspBtn.MouseButton1Click:Connect(function()
	settingsData.safeEsp = not settingsData.safeEsp
	saveConfig()
	TweenService:Create(safeEspCircle, TweenInfo.new(0.2), {Position = settingsData.safeEsp and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)}):Play()
	TweenService:Create(safeEspBtn, TweenInfo.new(0.2), {BackgroundColor3 = settingsData.safeEsp and greenColor or Color3.fromRGB(50, 55, 65)}):Play()
end)

safeInfoBtn.MouseButton1Click:Connect(function()
	settingsData.safeInfo = not settingsData.safeInfo
	saveConfig()
	TweenService:Create(safeInfoCircle, TweenInfo.new(0.2), {Position = settingsData.safeInfo and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)}):Play()
	TweenService:Create(safeInfoBtn, TweenInfo.new(0.2), {BackgroundColor3 = settingsData.safeInfo and greenColor or Color3.fromRGB(50, 55, 65)}):Play()
end)

----------------------------------------------------
-- 4. PLAYERS SECTION
----------------------------------------------------
local purpleColor = Color3.fromRGB(180, 140, 255)
local playerEspBtn, playerEspCircle = createToggleRow(playersContainer, "Players ESP (Highlight)", 5, settingsData.playerEsp, purpleColor)
local playerInfoBtn, playerInfoCircle = createToggleRow(playersContainer, "View Info (Text Above)", 45, settingsData.playerInfo, purpleColor)
local playerHpBtn, playerHpCircle = createToggleRow(playersContainer, "Player HP (Right Torso)", 85, settingsData.playerHp, greenColor)

createSliderRow(playersContainer, 125, settingsData.playerDist, purpleColor, function(newVal)
	settingsData.playerDist = newVal
	saveConfig()
end)

local playerHighlights = {}
local playerSingleGuis = {}
local playerHpTorsoGuis = {}

playerEspBtn.MouseButton1Click:Connect(function()
	settingsData.playerEsp = not settingsData.playerEsp
	saveConfig()
	TweenService:Create(playerEspCircle, TweenInfo.new(0.2), {Position = settingsData.playerEsp and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)}):Play()
	TweenService:Create(playerEspBtn, TweenInfo.new(0.2), {BackgroundColor3 = settingsData.playerEsp and purpleColor or Color3.fromRGB(50, 55, 65)}):Play()
end)

playerInfoBtn.MouseButton1Click:Connect(function()
	settingsData.playerInfo = not settingsData.playerInfo
	saveConfig()
	TweenService:Create(playerInfoCircle, TweenInfo.new(0.2), {Position = settingsData.playerInfo and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)}):Play()
	TweenService:Create(playerInfoBtn, TweenInfo.new(0.2), {BackgroundColor3 = settingsData.playerInfo and purpleColor or Color3.fromRGB(50, 55, 65)}):Play()
end)

playerHpBtn.MouseButton1Click:Connect(function()
	settingsData.playerHp = not settingsData.playerHp
	saveConfig()
	TweenService:Create(playerHpCircle, TweenInfo.new(0.2), {Position = settingsData.playerHp and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)}):Play()
	TweenService:Create(playerHpBtn, TweenInfo.new(0.2), {BackgroundColor3 = settingsData.playerHp and greenColor or Color3.fromRGB(50, 55, 65)}):Play()
end)

----------------------------------------------------
-- 5. SHOPZ SECTION
----------------------------------------------------
local orangeColor = Color3.fromRGB(255, 170, 50)
local shopEspBtn, shopEspCircle = createToggleRow(shopzContainer, "Shopz ESP (Highlight)", 5, settingsData.shopEsp, orangeColor)
local shopRestockBtn, shopRestockCircle = createToggleRow(shopzContainer, "Restock Time (Text Above)", 45, settingsData.shopRestock, orangeColor)

createSliderRow(shopzContainer, 85, settingsData.shopDist, orangeColor, function(newVal)
	settingsData.shopDist = newVal
	saveConfig()
end)

local shopHighlights = {}
local shopRestockGuis = {}

shopEspBtn.MouseButton1Click:Connect(function()
	settingsData.shopEsp = not settingsData.shopEsp
	saveConfig()
	TweenService:Create(shopEspCircle, TweenInfo.new(0.2), {Position = settingsData.shopEsp and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)}):Play()
	TweenService:Create(shopEspBtn, TweenInfo.new(0.2), {BackgroundColor3 = settingsData.shopEsp and orangeColor or Color3.fromRGB(50, 55, 65)}):Play()
end)

shopRestockBtn.MouseButton1Click:Connect(function()
	settingsData.shopRestock = not settingsData.shopRestock
	saveConfig()
	TweenService:Create(shopRestockCircle, TweenInfo.new(0.2), {Position = settingsData.shopRestock and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)}):Play()
	TweenService:Create(shopRestockBtn, TweenInfo.new(0.2), {BackgroundColor3 = settingsData.shopRestock and orangeColor or Color3.fromRGB(50, 55, 65)}):Play()
end)

----------------------------------------------------
-- GŁÓWNA PĘTLA
----------------------------------------------------
local frameCounter = 0

RunService.Heartbeat:Connect(function()
	frameCounter = frameCounter + 1
	local isSlowFrame = (frameCounter % 8 == 0)

	local char = player.Character
	local hrp = char and char:FindFirstChild("HumanoidRootPart")

	-- 1. Sejfy
	local bredMakurz = Workspace:FindFirstChild("Map") and Workspace.Map:FindFirstChild("BredMakurz")
	if bredMakurz then
		for _, item in pairs(bredMakurz:GetChildren()) do
			if item:IsA("Model") and (item.Name:lower():find("safe") or item.Name:lower():find("smallsafe")) then
				local mainPart = item:FindFirstChild("MainPart") or item.PrimaryPart or item:FindFirstChildWhichIsA("BasePart")
				local dist = (hrp and mainPart) and (hrp.Position - mainPart.Position).Magnitude or 9999

				if settingsData.safeEsp and dist <= settingsData.safeDist then
					local hl = safeHighlights[item]
					if not hl then
						hl = Instance.new("Highlight")
						hl.Adornee = item
						hl.FillTransparency = 0.5
						hl.OutlineTransparency = 0
						hl.Parent = item
						safeHighlights[item] = hl
					end
					local values = item:FindFirstChild("Values")
					local broken = values and values:FindFirstChild("Broken")
					if broken and broken.Value == false then
						hl.FillColor = Color3.fromRGB(0, 255, 100)
					else
						hl.FillColor = Color3.fromRGB(255, 40, 40)
					end
				else
					if safeHighlights[item] then safeHighlights[item]:Destroy(); safeHighlights[item] = nil end
				end

				if settingsData.safeInfo and dist <= settingsData.safeDist and mainPart then
					local bgui = safeBillboardGuis[item]
					if not bgui then
						bgui = Instance.new("BillboardGui")
						bgui.Size = UDim2.new(0, 180, 0, 60)
						bgui.StudsOffset = Vector3.new(0, 4, 0)
						bgui.AlwaysOnTop = true
						bgui.Adornee = mainPart
						bgui.Parent = item

						local txt = Instance.new("TextLabel")
						txt.Name = "Label"
						txt.Size = UDim2.new(1, 0, 1, 0)
						txt.BackgroundTransparency = 1
						txt.TextColor3 = Color3.fromRGB(255, 255, 255)
						txt.TextSize = 12
						txt.Font = Enum.Font.GothamBold
						txt.TextXAlignment = Enum.TextXAlignment.Center
						txt.Parent = bgui

						local stroke = Instance.new("UIStroke")
						stroke.Thickness = 1.5
						stroke.Parent = txt
						safeBillboardGuis[item] = bgui
					end
					local values = item:FindFirstChild("Values")
					local broken = values and values:FindFirstChild("Broken")
					local health = values and values:FindFirstChild("Health")
					bgui.Label.Text = string.format("[%s]\nStatus: %s\nHealth: %s", item.Name, (broken and broken.Value) and "BROKEN ❌" or "READY ✅", health and tostring(health.Value) or "N/A")
				else
					if safeBillboardGuis[item] then safeBillboardGuis[item]:Destroy(); safeBillboardGuis[item] = nil end
				end
			end
		end
	end

	-- 2. Gracze
	local charFolder = Workspace:FindFirstChild("Characters")
	if charFolder then
		for _, charModel in pairs(charFolder:GetChildren()) do
			if charModel:IsA("Model") and charModel ~= player.Character then
				local head = charModel:FindFirstChild("Head") or charModel:FindFirstChild("Torso")
				local torso = charModel:FindFirstChild("Torso") or charModel:FindFirstChild("HumanoidRootPart")
				local dist = (hrp and head) and (hrp.Position - head.Position).Magnitude or 9999

				if settingsData.playerEsp and dist <= settingsData.playerDist then
					local hl = playerHighlights[charModel]
					if not hl then
						hl = Instance.new("Highlight")
						hl.Adornee = charModel
						hl.FillColor = Color3.fromRGB(150, 150, 150)
						hl.OutlineColor = Color3.fromRGB(90, 90, 90)
						hl.FillTransparency = 0.5
						hl.OutlineTransparency = 0
						hl.Parent = charModel
						playerHighlights[charModel] = hl
					end
				else
					if playerHighlights[charModel] then playerHighlights[charModel]:Destroy(); playerHighlights[charModel] = nil end
				end

				if settingsData.playerInfo and dist <= settingsData.playerDist and head then
					local bgui = playerSingleGuis[charModel]
					if not bgui then
						bgui = Instance.new("BillboardGui")
						bgui.Size = UDim2.new(0, 230, 0, 80)
						bgui.StudsOffset = Vector3.new(0, 3.8, 0)
						bgui.AlwaysOnTop = true
						bgui.Adornee = head
						bgui.Parent = charModel

						local txt = Instance.new("TextLabel")
						txt.Name = "Label"
						txt.Size = UDim2.new(1, 0, 1, 0)
						txt.BackgroundTransparency = 1
						txt.TextColor3 = Color3.fromRGB(255, 230, 100)
						txt.TextSize = 11
						txt.Font = Enum.Font.GothamBold
						txt.TextXAlignment = Enum.TextXAlignment.Center
						txt.Parent = bgui

						local stroke = Instance.new("UIStroke")
						stroke.Thickness = 1.5
						stroke.Parent = txt
						playerSingleGuis[charModel] = bgui
					end

					if isSlowFrame then
						local tool = charModel:FindFirstChildWhichIsA("Tool")
						local toolStr = tool and tool.Name or "None"
						
						local displayList = {}
						local dispFolder = charModel:FindFirstChild("DisplayItems")
						if dispFolder then
							for _, d in pairs(dispFolder:GetChildren()) do table.insert(displayList, d.Name) end
						end
						local dispStr = #displayList > 0 and table.concat(displayList, ", ") or "None"

						local armorList = {}
						for _, child in pairs(charModel:GetChildren()) do
							if child:IsA("Folder") and child.Name ~= "DisplayItems" then
								table.insert(armorList, child.Name)
							end
						end
						local armorStr = #armorList > 0 and table.concat(armorList, ", ") or "None"

						bgui.Label.Text = string.format("[%s]\nHeld: %s | Display: %s\nArmor/Gear: %s", charModel.Name, toolStr, dispStr, armorStr)
					end
				else
					if playerSingleGuis[charModel] then playerSingleGuis[charModel]:Destroy(); playerSingleGuis[charModel] = nil end
				end

				if settingsData.playerHp and dist <= settingsData.playerDist and torso then
					local hpBgui = playerHpTorsoGuis[charModel]
					if not hpBgui then
						hpBgui = Instance.new("BillboardGui")
						hpBgui.Size = UDim2.new(0, 100, 0, 30)
						hpBgui.StudsOffset = Vector3.new(2.5, 0, 0)
						hpBgui.AlwaysOnTop = true
						hpBgui.Adornee = torso
						hpBgui.Parent = charModel

						local txt = Instance.new("TextLabel")
						txt.Name = "Label"
						txt.Size = UDim2.new(1, 0, 1, 0)
						txt.BackgroundTransparency = 1
						txt.TextColor3 = Color3.fromRGB(0, 255, 100)
						txt.TextSize = 13
						txt.Font = Enum.Font.GothamBold
						txt.TextXAlignment = Enum.TextXAlignment.Left
						txt.Parent = hpBgui

						local stroke = Instance.new("UIStroke")
						stroke.Thickness = 1.5
						stroke.Parent = txt
						playerHpTorsoGuis[charModel] = hpBgui
					end

					local humanoid = charModel:FindFirstChildOfClass("Humanoid")
					local hp = humanoid and humanoid.Health or 100
					local maxHp = humanoid and humanoid.MaxHealth or 100
					hpBgui.Label.Text = string.format("HP: %d/%d", math.floor(hp), math.floor(maxHp))
				else
					if playerHpTorsoGuis[charModel] then playerHpTorsoGuis[charModel]:Destroy(); playerHpTorsoGuis[charModel] = nil end
				end
			end
		end
	end

	-- 3. Shopz
	local shopzFolder = Workspace:FindFirstChild("Map") and Workspace.Map:FindFirstChild("Shopz")
	if shopzFolder then
		for _, shopModel in pairs(shopzFolder:GetChildren()) do
			if shopModel:IsA("Model") then
				local targetPart = shopModel:FindFirstChild("DealerMan") and shopModel.DealerMan:FindFirstChild("Head") 
					or shopModel:FindFirstChild("Head") 
					or shopModel:FindFirstChild("HumanoidRootPart") 
					or shopModel:FindFirstChildWhichIsA("BasePart")

				local dist = (hrp and targetPart) and (hrp.Position - targetPart.Position).Magnitude or 9999

				if settingsData.shopEsp and dist <= settingsData.shopDist then
					local hl = shopHighlights[shopModel]
					if not hl then
						hl = Instance.new("Highlight")
						hl.Adornee = shopModel
						hl.FillColor = Color3.fromRGB(255, 170, 50)
						hl.OutlineColor = Color3.fromRGB(200, 120, 20)
						hl.FillTransparency = 0.5
						hl.OutlineTransparency = 0
						hl.Parent = shopModel
						shopHighlights[shopModel] = hl
					end
				else
					if shopHighlights[shopModel] then shopHighlights[shopModel]:Destroy(); shopHighlights[shopModel] = nil end
				end

				if settingsData.shopRestock and dist <= settingsData.shopDist and targetPart then
					local restockBgui = shopRestockGuis[shopModel]
					if not restockBgui then
						restockBgui = Instance.new("BillboardGui")
						restockBgui.Size = UDim2.new(0, 180, 0, 50)
						restockBgui.StudsOffset = Vector3.new(0, 4, 0)
						restockBgui.AlwaysOnTop = true
						restockBgui.Adornee = targetPart
						restockBgui.Parent = shopModel

						local txt = Instance.new("TextLabel")
						txt.Name = "Label"
						txt.Size = UDim2.new(1, 0, 1, 0)
						txt.BackgroundTransparency = 1
						txt.TextColor3 = Color3.fromRGB(255, 200, 100)
						txt.TextSize = 12
						txt.Font = Enum.Font.GothamBold
						txt.TextXAlignment = Enum.TextXAlignment.Center
						txt.Parent = restockBgui

						local stroke = Instance.new("UIStroke")
						stroke.Thickness = 1.5
						stroke.Parent = txt
						shopRestockGuis[shopModel] = restockBgui
					end

					local restockValObj = shopModel:FindFirstChild("RestockTime")
					local totalSecs = (restockValObj and restockValObj:IsA("IntValue")) and restockValObj.Value or 0

					local mins = math.floor(totalSecs / 60)
					local secs = totalSecs % 60
					local timeStr = mins > 0 and string.format("%dm %ds", mins, secs) or string.format("%ds", secs)

					restockBgui.Label.Text = string.format("[%s]\nRestock in: %s", shopModel.Name, timeStr)
				else
					if shopRestockGuis[shopModel] then shopRestockGuis[shopModel]:Destroy(); shopRestockGuis[shopModel] = nil end
				end
			end
		end
	end
end)
