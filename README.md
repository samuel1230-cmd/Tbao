

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local function createESP(player)
    -- Verifica se o jogador não é o próprio
    if player == Players.LocalPlayer then return end

    local character = player.Character or player.CharacterAdded:Wait()
    local head = character:WaitForChild("Head")

    -- Cria a caixa para o ESP
    local espPart = Instance.new("Frame")
    espPart.Size = UDim2.new(0, 100, 0, 100) -- Tamanho da caixa
    espPart.BorderColor3 = Color3.fromRGB(255, 0, 0) -- Cor da borda da caixa
    espPart.BackgroundTransparency = 1 -- Deixa a parte de fundo invisível
    espPart.Name = "ESPBox"

    -- Adiciona um BillboardGui na cabeça do jogador
    local billboard = Instance.new("BillboardGui")
    billboard.Parent = head
    billboard.Adornee = head
    billboard.Size = UDim2.new(0, 100, 0, 100)
    billboard.StudsOffset = Vector3.new(0, 3, 0) -- Ajusta a posição da caixa acima da cabeça
    billboard.AlwaysOnTop = true

    espPart.Parent = billboard

    -- Função para atualizar a posição da caixa conforme o jogador se move
    local function updatePosition()
        while character and character.Parent do
            -- Atualiza a posição da caixa com base na posição da cabeça
            if head then
                billboard.Position = UDim2.new(0, head.Position.X, 0, head.Position.Y)
            end
            wait(0.1) -- Atualiza a posição a cada 0.1 segundos
        end
    end

    -- Inicia a atualização da posição
    updatePosition()
end

-- Conectar evento para criar o ESP quando um jogador entra no jogo
Players.PlayerAdded:Connect(function(player)
    player.CharacterAdded:Connect(function()
        createESP(player)
    end)
end)

-- Também cria o ESP para os jogadores que já estão no jogo
for _, player in pairs(Players:GetPlayers()) do
    if player.Character then
        createESP(player)
    end
end)
