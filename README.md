local player = game.Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()

local invisivel = false

function toggleInvis()
	invisivel = not invisivel
	
	for _, v in pairs(char:GetDescendants()) do
		if v:IsA("BasePart") then
			v.Transparency = invisivel and 1 or 0
			v.CanCollide = true
		end
	end
end

game:GetService("UserInputService").InputBegan:Connect(function(input)
	if input.KeyCode == Enum.KeyCode.E then
		toggleInvis()
	end
end)
