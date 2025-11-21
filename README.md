# Tambem
Nem sei
local player = game.Players.LocalPlayer
local savedPosition = nil

local screenGui = Instance.new("ScreenGui")
screenGui.Parent = player:WaitForChild("PlayerGui")

local saveBtn = Instance.new("TextButton")
saveBtn.Size = UDim2.new(0, 200, 0, 50)
saveBtn.Position = UDim2.new(0, 20, 0, 100)
saveBtn.Text = "SALVAR POSICAO"
saveBtn.TextScaled = true
saveBtn.Parent = screenGui

local tpBtn = Instance.new("TextButton")
tpBtn.Size = UDim2.new(0, 200, 0, 50)
tpBtn.Position = UDim2.new(0, 20, 0, 160)
tpBtn.Text = "TELEPORTAR"
tpBtn.TextScaled = true
tpBtn.Parent = screenGui

saveBtn.MouseButton1Click:Connect(function()
	local character = player.Character
	if character and character:FindFirstChild("HumanoidRootPart") then
		savedPosition = character.HumanoidRootPart.CFrame
	end
end)

tpBtn.MouseButton1Click:Connect(function()
	local character = player.Character
	if savedPosition and character and character:FindFirstChild("HumanoidRootPart") then
		character.HumanoidRootPart.CFrame = savedPosition
	end
end)
