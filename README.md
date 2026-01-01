-- Admin-Only Noclip Controller
-- Toggle with N key
-- Place as a LocalScript in StarterPlayerScripts

local Players = game:GetService("Players")
local PhysicsService = game:GetService("PhysicsService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local noclipEnabled = false
local COLLISION_GROUP = "NoClipPlayers"

-- 🔒 ADMIN USERNAMES
local ADMINS = {
    ["s0ul_4l1fe"] = true
}

local function isAdmin(plr)
    return ADMINS[plr.Name] == true
end

-- Create collision group safely
pcall(function()
    PhysicsService:CreateCollisionGroup(COLLISION_GROUP)
end)

PhysicsService:CollisionGroupSetCollidable(COLLISION_GROUP, COLLISION_GROUP, false)

local function setCharacterCollision(character, group, canCollide)
    for _, obj in ipairs(character:GetDescendants()) do
        if obj:IsA("BasePart") then
            PhysicsService:SetPartCollisionGroup(obj, group)
            obj.CanCollide = canCollide
        end
    end
end

local function enableNoclip()
    if player.Character then
        setCharacterCollision(player.Character, COLLISION_GROUP, false)
    end
end

local function disableNoclip()
    if player.Character then
        setCharacterCollision(player.Character, "Default", true)
    end
end

player.CharacterAdded:Connect(function()
    if noclipEnabled then
        task.wait(0.1)
        enableNoclip()
    end
end)

UserInputService.InputBegan:Connect(function(input, processed)
    if processed then return end
    if input.KeyCode == Enum.KeyCode.N then
        if not isAdmin(player) then return end

        noclipEnabled = not noclipEnabled
        if noclipEnabled then
            enableNoclip()
        else
            disableNoclip()
        end
    end
end)
