# FireballProjectileServer

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ServerStorage = game:GetService("ServerStorage")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")

local remoteEvent = ReplicatedStorage:WaitForChild("FireballProjectile")
local vfxFolder = ServerStorage:WaitForChild("FIREBALLVFX")
local fbTemplate = vfxFolder:WaitForChild("FB")
local explosionTemplate = vfxFolder:WaitForChild("Explosion")
local fireBallExplosionSound = Workspace:WaitForChild("FireBallExplosion")
local fireballSound = Workspace:WaitForChild("Fireball")

local PROJECTILE_SPEED = 200
local DELAY_BEFORE_FIRE = 1.35
local PROJECTILE_DISABLE_TIME = 10
local PROJECTILE_DESTROY_TIME = 11
local PLAYER_DAMAGE_MIN = 30
local PLAYER_DAMAGE_MAX = 40
local EXPLOSION_DURATION = 3
local EXPLOSION_CLEANUP = 4
local EXPLOSION_RADIUS = 40
local EXPLOSION_DPS = 80
local MAX_PART_SIZE = Vector3.new(50.386, 29.94, 3.955)
local SHAKE_DURATION = 1.35
local COOLDOWN_TIME = 10
local cooldowns = {}

local function hasFireballEquipped(character)
	for _, tool in ipairs(character:GetChildren()) do
		if tool:IsA("Tool") and tool.Name == "FIREBALL" then
			return true
		end
	end
	return false
end

local function setEmittersEnabled(attachment, enabled)
	for _, child in ipairs(attachment:GetChildren()) do
		if child:IsA("ParticleEmitter") then
			child.Enabled = enabled
		end
	end
end

local function shouldShake(part)
	local s = part.Size
	local partDims = {s.X, s.Y, s.Z}
	table.sort(partDims)
	local maxDims = {MAX_PART_SIZE.X, MAX_PART_SIZE.Y, MAX_PART_SIZE.Z}
	table.sort(maxDims)
	return partDims[1] <= maxDims[1] and partDims[2] <= maxDims[2] and partDims[3] <= maxDims[3]
end

local function shakePart(part)
	if not shouldShake(part) then return end
	part.Anchored = false
	part.CFrame = part.CFrame * CFrame.new(math.random(-50, 50) / 100, math.random(-50, 50) / 100, math.random(-50, 50) / 100)
	local startTime = tick()
	local connection
	connection = RunService.Heartbeat:Connect(function()
		local elapsed = tick() - startTime
		if elapsed >= SHAKE_DURATION or not part.Parent then
			connection:Disconnect()
			return
		end
		part.AssemblyLinearVelocity = Vector3.new(math.random(-100, 100) * 0.5, math.random(-50, 50), math.random(-100, 100) * 0.5)
		part.AssemblyAngularVelocity = Vector3.new(math.random(-30, 30), math.random(-30, 30), math.random(-30, 30))
	end)
end

local function findHumanoidsInRadius(position, radius)
	local results = {}
	for _, descendant in ipairs(Workspace:GetDescendants()) do
		if descendant:IsA("Humanoid") and descendant.Health > 0 then
			local char = descendant.Parent
			local hrp = char and char:FindFirstChild("HumanoidRootPart")
			if hrp and (hrp.Position - position).Magnitude <= radius then
				table.insert(results, descendant)
			end
		end
	end
	return results
end

local function createExplosion(position)
	local explosionPart = Instance.new("Part")
	explosionPart.Size = Vector3.new(0.1, 0.1, 0.1)
	explosionPart.Transparency = 1
	explosionPart.CanCollide = false
	explosionPart.Anchored = true
	explosionPart.CFrame = CFrame.new(position)
	explosionPart.Parent = Workspace

	local explosionClone = explosionTemplate:Clone()
	setEmittersEnabled(explosionClone, true)
	explosionClone.Parent = explosionPart

	local soundClone = fireBallExplosionSound:Clone()
	soundClone.Parent = explosionPart
	soundClone:Play()

	task.spawn(function()
		for _ = 1, EXPLOSION_DURATION do
			task.wait(1)
			local humanoids = findHumanoidsInRadius(position, EXPLOSION_RADIUS)
			for _, humanoid in ipairs(humanoids) do
				humanoid:TakeDamage(EXPLOSION_DPS)
			end
		end
		setEmittersEnabled(explosionClone, false)
		task.wait(EXPLOSION_CLEANUP - EXPLOSION_DURATION)
		if explosionPart.Parent then
			explosionPart:Destroy()
		end
	end)
end

remoteEvent.OnServerEvent:Connect(function(player)
	if cooldowns[player] then return end
	local character = player.Character
	if not character then return end
	if not hasFireballEquipped(character) then return end
	local hrp = character:FindFirstChild("HumanoidRootPart")
	if not hrp then return end

	cooldowns[player] = true
	task.delay(COOLDOWN_TIME, function()
		cooldowns[player] = nil
	end)

	local forwardDir = hrp.CFrame.LookVector
	local spawnPos = hrp.Position + forwardDir * 3

	task.wait(DELAY_BEFORE_FIRE)

	if not character.Parent or not character:FindFirstChild("HumanoidRootPart") then return end
	hrp = character:FindFirstChild("HumanoidRootPart")
	if not hrp then return end
	forwardDir = hrp.CFrame.LookVector
	spawnPos = hrp.Position + forwardDir * 3

	local projectilePart = Instance.new("Part")
	projectilePart.Size = Vector3.new(1, 1, 1)
	projectilePart.Transparency = 1
	projectilePart.CanCollide = false
	projectilePart.Anchored = false
	projectilePart.CFrame = CFrame.new(spawnPos, spawnPos + forwardDir)
	projectilePart.Parent = Workspace

	local fbClone = fbTemplate:Clone()
	setEmittersEnabled(fbClone, true)
	fbClone.Parent = projectilePart

	local launchSoundClone = fireballSound:Clone()
	launchSoundClone.Parent = projectilePart
	launchSoundClone:Play()

	local destroyed = false
	local hitPlayers = {}
	local ready = false

	task.delay(0.1, function()
		ready = true
	end)

	local velocityConnection
	velocityConnection = RunService.Heartbeat:Connect(function()
		if destroyed or not projectilePart.Parent then
			velocityConnection:Disconnect()
			return
		end
		projectilePart.AssemblyLinearVelocity = forwardDir * PROJECTILE_SPEED
	end)

	local function destroyProjectile(hitPosition, hitPart)
		if destroyed then return end
		destroyed = true
		if velocityConnection.Connected then
			velocityConnection:Disconnect()
		end
		setEmittersEnabled(fbClone, false)
		if hitPart and hitPart:IsA("BasePart") then
			shakePart(hitPart)
		end
		createExplosion(hitPosition)
		if projectilePart.Parent then
			projectilePart:Destroy()
		end
	end

	projectilePart.Touched:Connect(function(otherPart)
		if not ready or destroyed then return end
		if otherPart == projectilePart then return end
		if not otherPart:IsA("BasePart") then return end
		if otherPart:IsDescendantOf(character) then return end

		local ancestor = otherPart.Parent
		while ancestor and ancestor ~= Workspace do
			local humanoid = ancestor:FindFirstChildOfClass("Humanoid")
			if humanoid then
				if hitPlayers[ancestor] then return end
				hitPlayers[ancestor] = true
				humanoid:TakeDamage(math.random(PLAYER_DAMAGE_MIN, PLAYER_DAMAGE_MAX))
				return
			end
			ancestor = ancestor.Parent
		end

		destroyProjectile(projectilePart.Position, otherPart)
	end)

	task.delay(PROJECTILE_DISABLE_TIME, function()
		if not destroyed and fbClone.Parent then
			setEmittersEnabled(fbClone, false)
		end
	end)

	task.delay(PROJECTILE_DESTROY_TIME, function()
		if not destroyed then
			destroyed = true
			if velocityConnection.Connected then
				velocityConnection:Disconnect()
			end
			if projectilePart.Parent then
				projectilePart:Destroy()
			end
		end
	end)
end)

Players.PlayerRemoving:Connect(function(player)
	cooldowns[player] = nil
end)
