local CoreGui = game:GetService("CoreGui")
local Players = game:GetService("Players")
local player = Players.LocalPlayer

if CoreGui:FindFirstChild("CustomMenuGui") then
	CoreGui.CustomMenuGui:Destroy()
end

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "CustomMenuGui"
screenGui.Parent = CoreGui

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 190, 0, 150)
frame.Position = UDim2.new(0, 40, 0, 150)
frame.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
frame.BorderSizePixel = 0
frame.Active = true
frame.Draggable = true
frame.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = frame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 35)
title.Text = "  TIKFINITY Menu"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextSize = 14
title.TextXAlignment = Enum.TextXAlignment.Left
title.BackgroundColor3 = Color3.fromRGB(40, 40, 60)
title.Parent = frame

local titleCorner = Instance.new("UICorner")
titleCorner.CornerRadius = UDim.new(0, 10)
titleCorner.Parent = title

local minBtn = Instance.new("TextButton")
minBtn.Size = UDim2.new(0, 30, 0, 30)
minBtn.Position = UDim2.new(1, -33, 0, 2.5)
minBtn.Text = "-"
minBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
minBtn.TextSize = 18
minBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 85)
minBtn.Parent = title

local minCorner = Instance.new("UICorner")
minCorner.CornerRadius = UDim.new(0, 6)
minCorner.Parent = minBtn

-- دوگمەی سجن لەگەڵ قەبارەی گەورە و دەنگی دڵنیاکراوە
local jailBtn = Instance.new("TextButton")
jailBtn.Size = UDim2.new(0.9, 0, 0, 35)
jailBtn.Position = UDim2.new(0.05, 0, 0, 45)
jailBtn.Text = "Jail: OFF 🔴"
jailBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
jailBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
jailBtn.Parent = frame

local c1 = Instance.new("UICorner") c1.CornerRadius = UDim.new(0, 6) c1.Parent = jailBtn

local jailed = false
local cageModel = nil

jailBtn.MouseButton1Click:Connect(function()
	jailed = not jailed
	local char = player.Character
	local rp = char and char:FindFirstChild("HumanoidRootPart")
	if not rp then return end

	if jailed then
		jailBtn.Text = "Jail: ON 🟢"
		jailBtn.BackgroundColor3 = Color3.fromRGB(50, 200, 50)

		cageModel = Instance.new("Model")
		cageModel.Name = "AdminJail"
		cageModel.Parent = workspace

		local spawnCFrame = rp.CFrame
		local size = 9.0
		local height = 11.0

		-- دروستکردنی ستوونە ئاسنینەکانی دەوروبەر
		local barSpacing = 0.9
		for xPos = -size/2, size/2, barSpacing do
			for _, zMultiplier in ipairs({-1, 1}) do
				local bar1 = Instance.new("Part")
				bar1.Size = Vector3.new(0.25, height, 0.25)
				bar1.CFrame = spawnCFrame * CFrame.new(xPos, 0, (size/2) * zMultiplier)
				bar1.Anchored = true
				bar1.CanCollide = true
				bar1.BrickColor = BrickColor.new("Dark stone grey")
				bar1.Material = Enum.Material.Metal
				bar1.Parent = cageModel

				local bar2 = Instance.new("Part")
				bar2.Size = Vector3.new(0.25, height, 0.25)
				bar2.CFrame = spawnCFrame * CFrame.new((size/2) * zMultiplier, 0, xPos)
				bar2.Anchored = true
				bar2.CanCollide = true
				bar2.BrickColor = BrickColor.new("Dark stone grey")
				bar2.Material = Enum.Material.Metal
				bar2.Parent = cageModel
			end
		end

		-- سەری تەختی قەفەسەکە
		local topPlate = Instance.new("Part")
		topPlate.Size = Vector3.new(size + 0.6, 0.4, size + 0.6)
		topPlate.CFrame = spawnCFrame * CFrame.new(0, height/2, 0)
		topPlate.Anchored = true
		topPlate.CanCollide = true
		topPlate.BrickColor = BrickColor.new("Dark stone grey")
		topPlate.Material = Enum.Material.SmoothPlastic
		topPlate.Parent = cageModel

		-- بنکەی سجنەکە
		local bottomPlate = Instance.new("Part")
		bottomPlate.Size = Vector3.new(size + 0.6, 0.3, size + 0.6)
		bottomPlate.CFrame = spawnCFrame * CFrame.new(0, -height/2, 0)
		bottomPlate.Anchored = true
		bottomPlate.CanCollide = true
		bottomPlate.BrickColor = BrickColor.new("Dark stone grey")
		bottomPlate.Material = Enum.Material.Metal
		bottomPlate.Parent = cageModel

		-- لێدانی دەنگەکە ڕاستەوخۆ لە نزیک یاریزانەکە بۆ دڵنیابوون لە کارابوونی
		local sound = Instance.new("Sound")
		sound.SoundId = "rbxassetid://4590657391"
		sound.Volume = 5
		sound.Parent = rp
		sound:Play()
		game:GetService("Debris"):AddItem(sound, 3)
	else
		jailBtn.Text = "Jail: OFF 🔴"
		jailBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
		if cageModel then
			cageModel:Destroy()
			cageModel = nil
		end
	end
end)

-- لینکی تیکتۆک
local tiktokLabel = Instance.new("TextLabel")
tiktokLabel.Size = UDim2.new(0.9, 0, 0, 25)
tiktokLabel.Position = UDim2.new(0.05, 0, 0, 95)
tiktokLabel.Text = "tiktok.com/@e68a4"
tiktokLabel.TextColor3 = Color3.fromRGB(170, 170, 200)
tiktokLabel.TextSize = 12
tiktokLabel.BackgroundTransparency = 1
tiktokLabel.Parent = frame

-- کۆنتڕۆڵی کەمکردنەوەی مۆنیۆ (-) و (+)
local minimized = false
minBtn.MouseButton1Click:Connect(function()
	minimized = not minimized
	if minimized then
		minBtn.Text = "+"
		jailBtn.Visible = false
		tiktokLabel.Visible = false
		frame.Size = UDim2.new(0, 190, 0, 35)
	else
		minBtn.Text = "-"
		jailBtn.Visible = true
		tiktokLabel.Visible = true
		frame.Size = UDim2.new(0, 190, 0, 150)
	end
end)
