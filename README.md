--[[
  Brainrot Evolution – Ultra Auto Event + Auto Best Pets + Auto Farm + Auto Rewards
  Compatible con KRNL
--]]

local player = game.Players.LocalPlayer
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")

-- Espera que los eventos estén cargados
local function waitForEvent(name)
    while not ReplicatedStorage:FindFirstChild(name) do
        wait(0.5)
    end
    return ReplicatedStorage[name]
end

local EquipPetEvent = waitForEvent("EquipPet")
local AttackEvent = waitForEvent("Attack")
local ClaimRewardEvent = waitForEvent("ClaimReward") -- Ajustar según el nombre exacto en el juego

-- Función para equipar el mejor pet automáticamente
local function equipBestPet()
    if player:FindFirstChild("Pets") then
        local pets = player.Pets:GetChildren()
        table.sort(pets, function(a,b)
            return a.Power.Value > b.Power.Value
        end)
        if #pets > 0 then
            EquipPetEvent:FireServer(pets[1])
        end
    end
end

-- Función para atacar un boss/evento específico
local function attackBoss(boss)
    local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
    if hrp and boss:FindFirstChild("HumanoidRootPart") then
        -- Mover ligeramente sobre el boss para seguridad
        hrp.CFrame = boss.HumanoidRootPart.CFrame + Vector3.new(0,5,0)
        AttackEvent:FireServer(boss)
        equipBestPet()
    end
end

-- Función para detectar y atacar todos los bosses activos
local function autoEvent()
    while true do
        wait(0.5)
        local bosses = {}
        for _, obj in pairs(Workspace:GetChildren()) do
            if obj.Name:find("EventBoss") and obj:FindFirstChild("HumanoidRootPart") then
                table.insert(bosses, obj)
            end
        end
        -- Ordenar bosses por HP descendente para atacar primero los más fuertes
        table.sort(bosses, function(a,b)
            return (b:FindFirstChild("Humanoid") and b.Humanoid.Health or 0) < (a:FindFirstChild("Humanoid") and a.Humanoid.Health or 0)
        end)
        for _, boss in pairs(bosses) do
            attackBoss(boss)
        end
    end
end

-- Función para reclamar recompensas automáticamente
local function autoClaim()
    while true do
        wait(1)
        local rewards = Workspace:FindFirstChild("EventRewards")
        if rewards then
            for _, reward in pairs(rewards:GetChildren()) do
                ClaimRewardEvent:FireServer(reward)
            end
        end
    end
end

-- Detecta eventos automáticamente aunque no haya boss visible
local function detectEvent()
    while true do
        wait(5)
        local eventActive = Workspace:FindFirstChild("EventActive") -- Ajustar nombre según el juego
        if eventActive and eventActive.Value == true then
            print("[AutoEvent] Evento activo detectado.")
            spawn(autoEvent)
            spawn(autoClaim)
            break
        end
    end
end

-- Ejecutar detección de eventos
spawn(detectEvent)
