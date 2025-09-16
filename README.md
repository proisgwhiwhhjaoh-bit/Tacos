-- Função para encontrar e acionar RemoteEvent
function getRemote(eventName)
    for _, v in pairs(game:GetService("ReplicatedStorage"):GetDescendants()) do
        if v:IsA("RemoteEvent") and v.Name == eventName then
            return v
        end
    end
    return nil
end

-- Função automática para plantar, regar e colher
local plantRemote = getRemote("PlantSeed")
local waterRemote = getRemote("WaterPlant")
local harvestRemote = getRemote("HarvestPlant")

while true do
    if plantRemote then
        plantRemote:FireServer("SuperSeed") -- Substitua pelo nome da semente rara
    end
    wait(1)
    if waterRemote then
        waterRemote:FireServer()
    end
    wait(1)
    if harvestRemote then
        harvestRemote:FireServer()
    end
    wait(2)
end
