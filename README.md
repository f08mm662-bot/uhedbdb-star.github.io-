-- ================================================================
-- BULLET TRACERS  (only you see them - drawn when the game counts a shot)
-- ================================================================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local L = Players.LocalPlayer

local S = {
	Tracers = true,          -- شغّال
	TracerColor = "Red"      -- اللون
}

local TR = { last = tonumber(L:GetAttribute("TotalBullet")) or 0 }

TR.COLORS = {
	Red = Color3.fromRGB(255, 40, 40),
	White = Color3.new(1, 1, 1),
	Gold = Color3.fromRGB(255, 200, 40),
	Blue = Color3.fromRGB(60, 160, 255),
	Green = Color3.fromRGB(60, 255, 100),
	Purple = Color3.fromRGB(180, 80, 255)
}

local function char()
	return L.Character
end

function TR.draw()
	local cam = workspace.CurrentCamera
	local c = char()
	local tool = c and c:FindFirstChildOfClass("Tool")
	if not (cam and tool) then return end

	local from
	for _, d in ipairs(tool:GetDescendants()) do
		local n = d.Name:lower()
		if n:find("muzzle") or n:find("firepoint") or n:find("barrel") then
			if d:IsA("Attachment") then
				from = d.WorldPosition
				break
			elseif d:IsA("BasePart") then
				from = d.Position
				break
			end
		end
	end

	local hd = tool:FindFirstChild("Handle")
	from = from or (hd and hd.Position)
	if not from then return end

	-- الاتجاه: من فوهة السلاح إلى مكان الطلقة
	local to
	local vp = cam.ViewportSize
	local ray = cam:ViewportPointToRay(vp.X / 2, vp.Y / 2)
	local rp = RaycastParams.new()
	rp.FilterType = Enum.RaycastFilterType.Exclude
	rp.FilterDescendantsInstances = { c, workspace:FindFirstChild("GunIgnore") }
	local hit = workspace:Raycast(ray.Origin, ray.Direction * 1000, rp)
	to = hit and hit.Position or (ray.Origin + ray.Direction * 1000)

	local len = (to - from).Magnitude
	local p = Instance.new("Part")
	p.Anchored = true
	p.CanCollide = false
	p.CanTouch = false
	p.CastShadow = false
	pcall(function() p.CanQuery = false end)
	p.Material = Enum.Material.Neon
	p.Color = TR.COLORS[S.TracerColor] or TR.COLORS.Red
	p.Size = Vector3.new(0.12, 0.12, len)
	p.CFrame = CFrame.lookAt(from, to) * CFrame.new(0, 0, -len / 2)
	p.Parent = cam

	task.spawn(function()
		for k = 1, 8 do
			p.Transparency = k / 8
			task.wait(0.04)
		end
		p:Destroy()
	end)
end

-- يشتغل كل ما اللعبة تسجل طلقة جديدة
L:GetAttributeChangedSignal("TotalBullet"):Connect(function()
	local n = tonumber(L:GetAttribute("TotalBullet")) or 0
	if n > TR.last and S.Tracers then
		pcall(TR.draw)
	end
	TR.last = n
end)

print("Bullet Tracers loaded (Red)")