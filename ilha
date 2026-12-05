--[[
    PRIME X - AUTO MINERADOR MOBILE
    Bolinha preta arrastavel com contador e controle de mineracao.
    Mantida a logica original de mineracao, venda e retorno.
]]

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")
local RunService = game:GetService("RunService")
local VirtualUser = game:GetService("VirtualUser")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")
local env = (type(getgenv) == "function" and getgenv()) or _G

pcall(function()
    Player.Idled:Connect(function()
        pcall(function()
            VirtualUser:CaptureController()
            VirtualUser:ClickButton2(Vector2.new(0, 0))
        end)
    end)
end)

-- Encerra apenas uma execucao anterior do minerador.
if env.XLZMinerador then
    env.XLZMinerador.Running = false
    env.XLZMinerador.Mining = false
end

local oldGui = PlayerGui:FindFirstChild("PRIMEXPanel")
if oldGui then oldGui:Destroy() end

-- Interface minima: apenas uma bolinha preta com contador.
local BLACK = Color3.fromRGB(0, 0, 0)
local WHITE = Color3.fromRGB(245, 245, 245)
local EDGE = Color3.fromRGB(48, 48, 48)

local Gui = Instance.new("ScreenGui")
Gui.Name = "PRIMEXPanel"
Gui.ResetOnSpawn = false
Gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
Gui.Parent = PlayerGui

local OpenButton = Instance.new("TextButton")
OpenButton.Name = "BotaoMinerador"
OpenButton.Size = UDim2.fromOffset(76, 76)
OpenButton.Position = UDim2.new(0, 18, 0.5, -38)
OpenButton.BackgroundColor3 = BLACK
OpenButton.BorderSizePixel = 0
OpenButton.Text = ""
OpenButton.TextColor3 = WHITE
OpenButton.TextSize = 11
OpenButton.Font = Enum.Font.GothamBold
OpenButton.AutoButtonColor = false
OpenButton.Active = true
OpenButton.Parent = Gui
Instance.new("UICorner", OpenButton).CornerRadius = UDim.new(1, 0)

local orbStroke = Instance.new("UIStroke")
orbStroke.Color = EDGE
orbStroke.Thickness = 1.5
orbStroke.Parent = OpenButton

-- Icone monocromatico e contador compacto dentro da bolinha.
local PickaxeIcon = Instance.new("TextLabel")
PickaxeIcon.Name = "IconePicareta"
PickaxeIcon.BackgroundTransparency = 1
PickaxeIcon.AnchorPoint = Vector2.new(0.5, 0.5)
PickaxeIcon.Position = UDim2.new(0.5, 0, 0.39, 0)
PickaxeIcon.Size = UDim2.fromOffset(42, 38)
PickaxeIcon.Font = Enum.Font.GothamBold
PickaxeIcon.Text = "⛏"
PickaxeIcon.TextColor3 = WHITE
PickaxeIcon.TextSize = 31
PickaxeIcon.Active = false
PickaxeIcon.Parent = OpenButton

local CounterBadge = Instance.new("TextLabel")
CounterBadge.Name = "ContadorMinerios"
CounterBadge.AnchorPoint = Vector2.new(0.5, 1)
CounterBadge.Position = UDim2.new(0.5, 0, 1, -8)
CounterBadge.Size = UDim2.fromOffset(42, 17)
CounterBadge.BackgroundColor3 = Color3.fromRGB(38, 38, 38)
CounterBadge.BorderSizePixel = 0
CounterBadge.Font = Enum.Font.GothamBold
CounterBadge.Text = "0/9"
CounterBadge.TextColor3 = WHITE
CounterBadge.TextSize = 10
CounterBadge.Active = false
CounterBadge.Parent = OpenButton
Instance.new("UICorner", CounterBadge).CornerRadius = UDim.new(1, 0)

-- Arrastar a bolinha; um toque/clique sem arrastar ativa ou desativa a mineracao.
local draggingOrb = false
local draggedOrb = false
local dragInput = nil
local dragStart = nil
local orbStart = nil
local alternarMinerador

OpenButton.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
        draggingOrb = true
        draggedOrb = false
        dragInput = input
        dragStart = input.Position
        orbStart = OpenButton.Position
    end
end)

OpenButton.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)

UIS.InputChanged:Connect(function(input)
    if draggingOrb and (input == dragInput
        or input.UserInputType == Enum.UserInputType.MouseMovement) then
        local delta = input.Position - dragStart
        if delta.Magnitude > 6 then
            draggedOrb = true
        end
        OpenButton.Position = UDim2.new(
            orbStart.X.Scale, orbStart.X.Offset + delta.X,
            orbStart.Y.Scale, orbStart.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if draggingOrb and (input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch) then
        draggingOrb = false
        dragInput = nil
        if not draggedOrb and alternarMinerador then
            alternarMinerador()
        end
    end
end)

-- =========================================================
-- AUTO MINERADOR INTEGRADO | versao mobile
-- =========================================================
--[[
    XLZ HUB | AUTO MINERADOR
    - Exige que a picareta ja esteja equipada ao iniciar
    - Depois da venda, pressiona 1 para selecionar o primeiro slot
    - Remove o ponto A e percorre os quatro pontos restantes
    - Voo suave ate os pontos, com estabilizacao ao chegar
    - Aproxima do minerio e aguarda o prompt ficar disponivel
    - Mantem a orientacao final de cada destino
    - Cooldown individual de 20 segundos por minerio
    - Vende automaticamente a cada 9 minerios (90 de inventario)
    - Retorna e continua minerando sem desligar o painel
    - Contador e controle em uma unica bolinha flutuante
]]

local ProximityPromptService = game:GetService("ProximityPromptService")
local VirtualInputManager = game:GetService("VirtualInputManager")

if env.XLZMinerador then
    env.XLZMinerador.Running = false
    env.XLZMinerador.Mining = false
end

local State = {
    Running = true, Mining = false, Speed = 16,
    HoldTime = 16, OreCooldown = 20, LastOre = {},
    Status = "Aguardando inicio", Flying = false, PointIndex = 1,
    VisiblePrompts = {}
}
env.XLZMinerador = State

local ORES_POR_VENDA = 9
local MineriosDesdeVenda = 0

-- Detecta o momento exato em que o prompt aparece na tela do jogador.
ProximityPromptService.PromptShown:Connect(function(prompt)
    State.VisiblePrompts[prompt] = true
end)
ProximityPromptService.PromptHidden:Connect(function(prompt)
    State.VisiblePrompts[prompt] = nil
end)

-- Ponto A removido. Ordem fixa: antigos pontos 2 -> 3 -> 4 -> 5 -> repetir.
-- A rotacao dos CFrames mantem o personagem reto e virado conforme cada local.
local Points = {
    CFrame.new(354.671967, -0.109608, 2031.210693, -0.971223, 0, 0.238173, 0, 1, 0, -0.238173, 0, -0.971223),
    CFrame.new(354.370209, 1.051181, 2002.388550, 0.873217, 0, 0.487332, 0, 1, 0, -0.487332, 0, 0.873217),
    CFrame.new(409.504974, 4.854165, 1993.255737, 0.970323, 0, -0.241813, 0, 1, 0, 0.241813, 0, 0.970323),
    CFrame.new(408.488556, 7.248827, 2028.808472, -0.135797, 0, -0.990737, 0, 1, 0, 0.990737, 0, -0.135797)
}

local Character, Humanoid, Root

local function refreshCharacter()
    Character = Player.Character or Player.CharacterAdded:Wait()
    Humanoid = Character:WaitForChild("Humanoid")
    Root = Character:WaitForChild("HumanoidRootPart")
end

refreshCharacter()

local MiningCameraConnection = nil
local SavedCameraType, SavedCameraSubject = nil, nil
local SavedMinZoom, SavedMaxZoom = nil, nil

local function pararCameraMineracao(restaurar)
    if MiningCameraConnection then
        MiningCameraConnection:Disconnect()
        MiningCameraConnection = nil
    end
    local camera = Workspace.CurrentCamera
    if restaurar and camera then
        camera.CameraType = SavedCameraType or Enum.CameraType.Custom
        camera.CameraSubject = SavedCameraSubject or Humanoid
        if SavedMinZoom then Player.CameraMinZoomDistance = SavedMinZoom end
        if SavedMaxZoom then Player.CameraMaxZoomDistance = SavedMaxZoom end
    end
end

local function iniciarCameraSuperior()
    local camera = Workspace.CurrentCamera
    if not camera then return end
    if not SavedCameraType then
        SavedCameraType = camera.CameraType
        SavedCameraSubject = camera.CameraSubject
        SavedMinZoom = Player.CameraMinZoomDistance
        SavedMaxZoom = Player.CameraMaxZoomDistance
    end
    pararCameraMineracao(false)
    camera.CameraType = Enum.CameraType.Scriptable
    MiningCameraConnection = RunService.RenderStepped:Connect(function()
        local root = Root
        if State.Running and State.Mining and root and root.Parent then
            local foco = root.Position + Vector3.new(0, 1.5, 0)
            camera.CFrame = CFrame.lookAt(root.Position + Vector3.new(0, 15, 0), foco)
            camera.Focus = CFrame.new(foco)
        end
    end)
end

local function enquadrarCameraNoNpc(parteNpc)
    pararCameraMineracao(false)
    local camera = Workspace.CurrentCamera
    local character = Player.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")
    if not camera or not character or not root or not parteNpc or not parteNpc.Parent then return end
    camera.CameraType = Enum.CameraType.Scriptable
    local direcao = root.Position - parteNpc.Position
    direcao = Vector3.new(direcao.X, 0, direcao.Z)
    if direcao.Magnitude < 0.1 then direcao = Vector3.new(0, 0, 1) end
    direcao = direcao.Unit
    local foco = parteNpc.Position + Vector3.new(0, 2.2, 0)
    local posCamera = root.Position + direcao * 13 + Vector3.new(0, 6, 0)
    camera.CFrame = CFrame.lookAt(posCamera, foco)
    camera.Focus = CFrame.new(foco)
    Player.CameraMinZoomDistance = 12
    Player.CameraMaxZoomDistance = 18
end

local function voltarCameraSuperior()
    if State.Running and State.Mining then
        iniciarCameraSuperior()
    else
        pararCameraMineracao(true)
    end
end

local OriginalCollisions = {}
local stopFlight
Player.CharacterAdded:Connect(function()
    if stopFlight then stopFlight() end
    OriginalCollisions = {}
    task.wait(0.75)
    if State.Running then
        refreshCharacter()
        State.Flying = false
    end
end)

local function getChild(parent, name, timeout)
    if not parent then return nil end
    local ok, result = pcall(function()
        return parent:WaitForChild(name, timeout or 8)
    end)
    return ok and result or nil
end

local Construcoes = getChild(workspace, "Construcoes", 8)
local MineFolder = getChild(Construcoes, "Minerador", 8)

local PickPrompt
if MineFolder then
    -- Primeiro tenta a hierarquia original; depois procura o prompt por toda a pasta.
    local pickFolder = MineFolder:FindFirstChild("PegarPicareta", true)
    local pickBlock = pickFolder and pickFolder:FindFirstChild("ProximityBlock", true)
    PickPrompt = pickBlock and pickBlock:FindFirstChildWhichIsA("ProximityPrompt", true)

    if not PickPrompt then
        for _, obj in ipairs(MineFolder:GetDescendants()) do
            if obj:IsA("ProximityPrompt") then
                local label = string.lower((obj.ActionText or "") .. " " .. (obj.ObjectText or "") .. " " .. obj:GetFullName())
                if string.find(label, "picareta", 1, true) or string.find(label, "pickaxe", 1, true) then
                    PickPrompt = obj
                    break
                end
            end
        end
    end
end

if not MineFolder then
    warn("[XLZ] Nao encontrei Workspace.Construcoes.Minerador.")
elseif not PickPrompt then
    warn("[XLZ] Pasta Minerador encontrada, mas nenhum prompt de picareta foi identificado.")
end

-- ProximityPrompt pode estar dentro de um Attachment. Nesse caso, a peca
-- fica acima dele na hierarquia, nao dentro dele.
local function getPromptPart(prompt)
    if not prompt or not prompt.Parent then return nil end

    -- Prompt pode estar diretamente numa BasePart...
    local current = prompt.Parent
    while current and current ~= workspace do
        if current:IsA("BasePart") then
            return current
        end

        -- ...ou dentro de um Model chamado Pedra. Nesse caso, procura
        -- a peca mais proxima do personagem em vez de retornar nil.
        if current:IsA("Model") then
            if current.PrimaryPart then
                return current.PrimaryPart
            end

            local character = Player.Character
            local root = character and character:FindFirstChild("HumanoidRootPart")
            local bestPart, bestDistance = nil, math.huge
            for _, descendant in ipairs(current:GetDescendants()) do
                if descendant:IsA("BasePart") then
                    local distance = root and (descendant.Position - root.Position).Magnitude or 0
                    if distance < bestDistance then
                        bestPart, bestDistance = descendant, distance
                    end
                end
            end
            if bestPart then return bestPart end
        end
        current = current.Parent
    end
    return nil
end

local function horizontalDistance(a, b)
    local dx, dz = a.X - b.X, a.Z - b.Z
    return math.sqrt(dx * dx + dz * dz)
end

local function isMiningPrompt(prompt)
    if not prompt or not prompt:IsA("ProximityPrompt") then return false end
    local action = string.lower(prompt.ActionText or "")
    local object = string.lower(prompt.ObjectText or "")
    return string.find(action, "miner", 1, true) ~= nil
        or string.find(action, "mine", 1, true) ~= nil
        or string.find(object, "miner", 1, true) ~= nil
        or string.find(object, "mine", 1, true) ~= nil
end

local function getHumanoidRoot()
    if not Character or not Character.Parent or not Humanoid or not Humanoid.Parent
        or not Root or not Root.Parent then
        refreshCharacter()
    end
    return Humanoid, Root
end

-- Confere se a picareta ja esta na mao antes de iniciar a mineracao.
local function hasEquippedPickaxe()
    if not Character then return false end
    for _, item in ipairs(Character:GetChildren()) do
        if item:IsA("Tool") then
            local n = string.lower(item.Name)
            if string.find(n, "picareta", 1, true) or string.find(n, "pickaxe", 1, true) then
                return true
            end
        end
    end
    return false
end

-- Caminhada normal com Pathfinding: velocidade ajustavel, curvas suaves
-- e tentativa de pulo quando detectar que o personagem ficou preso.
local FlightVelocity, FlightGyro
local NoclipConnection
local SavedAutoRotate

-- Atravessa somente paredes/pecas com o proprio personagem enquanto ativo.
-- Os valores originais de CanCollide sao restaurados ao desativar.
local function setCharacterNoclip(enabled)
    if enabled then
        if NoclipConnection then return end
        local function applyNoClip()
            if not Character or not Character.Parent then return end
            for _, part in ipairs(Character:GetDescendants()) do
                if part:IsA("BasePart") then
                    if OriginalCollisions[part] == nil then
                        OriginalCollisions[part] = part.CanCollide
                    end
                    part.CanCollide = false
                end
            end
        end
        applyNoClip()
        NoclipConnection = RunService.Stepped:Connect(applyNoClip)
    else
        if NoclipConnection then
            NoclipConnection:Disconnect()
            NoclipConnection = nil
        end
        for part, wasCollidable in pairs(OriginalCollisions) do
            if part and part.Parent then
                pcall(function() part.CanCollide = wasCollidable end)
            end
        end
        table.clear(OriginalCollisions)
    end
end

stopFlight = function()
    -- Desliga primeiro o noclip e devolve as colisoes originais.
    setCharacterNoclip(false)
    if FlightVelocity then pcall(function() FlightVelocity:Destroy() end) end
    if FlightGyro then pcall(function() FlightGyro:Destroy() end) end
    FlightVelocity, FlightGyro = nil, nil
    State.Flying = false

    -- Recupera o controle normal do personagem ao desligar.
    local savedAutoRotate = SavedAutoRotate
    SavedAutoRotate = nil
    local hum = Humanoid
    local root = Root
    if hum and hum.Parent then
        pcall(function()
            hum.PlatformStand = false
            hum.Sit = false
            hum.AutoRotate = (savedAutoRotate == nil and true or savedAutoRotate)
            hum:ChangeState(Enum.HumanoidStateType.GettingUp)
            task.delay(0.15, function()
                if hum.Parent and not State.Mining then
                    hum:ChangeState(Enum.HumanoidStateType.Running)
                end
            end)
        end)
    end
    if root and root.Parent then
        pcall(function()
            root.AssemblyLinearVelocity = Vector3.zero
            root.AssemblyAngularVelocity = Vector3.zero
        end)
    end
end

local function getFlightControl(root)
    setCharacterNoclip(true)
    if Humanoid and SavedAutoRotate == nil then SavedAutoRotate = Humanoid.AutoRotate end
    if not FlightVelocity or not FlightVelocity.Parent then
        FlightVelocity = Instance.new("BodyVelocity")
        FlightVelocity.Name = "XLZ_FlightVelocity"
        FlightVelocity.MaxForce = Vector3.new(1e9, 1e9, 1e9)
        FlightVelocity.P = 50000
        FlightVelocity.Velocity = Vector3.zero
        FlightVelocity.Parent = root
    end
    if not FlightGyro or not FlightGyro.Parent then
        FlightGyro = Instance.new("BodyGyro")
        FlightGyro.Name = "XLZ_FlightGyro"
        FlightGyro.MaxTorque = Vector3.new(1e9, 1e9, 1e9)
        FlightGyro.P = 50000
        FlightGyro.D = 1500
        FlightGyro.CFrame = root.CFrame
        FlightGyro.Parent = root
    end
    State.Flying = true
    return FlightVelocity, FlightGyro
end

local function holdPosition(rotation)
    local hum, root = getHumanoidRoot()
    if not root or not hum then return false end
    local bv, bg = getFlightControl(root)
    bv.Velocity = Vector3.zero
    if rotation then bg.CFrame = CFrame.new(root.Position) * rotation end
    hum:ChangeState(Enum.HumanoidStateType.Physics)
    State.Status = "Posicao estabilizada; aguardando interacao"
    return true
end

-- Voo suave em linha direta. O controle permanece ativo ao chegar,
-- mantendo o personagem estabilizado no ponto ate a proxima tarefa.
local function walkTo(targetCFrame, stopWhenPrompt)
    if not State.Running or not State.Mining then return false end
    local hum, root = getHumanoidRoot()
    if not hum or hum.Health <= 0 or not root then return false end

    local targetPosition = typeof(targetCFrame) == "CFrame" and targetCFrame.Position or targetCFrame
    local targetRotation = typeof(targetCFrame) == "CFrame" and targetCFrame.Rotation or root.CFrame.Rotation
    local bv, bg = getFlightControl(root)
    local started = os.clock()
    local lastPosition = root.Position
    local lastProgress = os.clock()
    local maxTime = math.max(12, (root.Position - targetPosition).Magnitude / math.max(State.Speed, 8) * 3 + 12)
    local reached = false

    hum.AutoRotate = false
    hum:ChangeState(Enum.HumanoidStateType.Physics)
    State.Status = "Voando ate o ponto " .. tostring(State.PointIndex)

    while State.Running and State.Mining and hum.Health > 0 and os.clock() - started < maxTime do
        -- Durante a aproximacao, interrompe o voo no instante em que o
        -- ProximityPrompt alvo fica visivel na tela.
        if stopWhenPrompt and State.VisiblePrompts[stopWhenPrompt] then
            reached = true
            break
        end

        local delta = targetPosition - root.Position
        local distance = delta.Magnitude
        bg.CFrame = CFrame.new(root.Position) * targetRotation

        if distance <= 2.0 then
            reached = true
            break
        end

        local speed = math.clamp(State.Speed * 2.5, 30, 85)
        local velocity = delta.Unit * math.min(speed, math.max(8, distance * 3))
        bv.Velocity = velocity

        if (root.Position - lastPosition).Magnitude > 0.5 then
            lastPosition = root.Position
            lastProgress = os.clock()
        elseif os.clock() - lastProgress > 2.5 then
            -- Pequeno impulso vertical para sair de enroscos.
            bv.Velocity = velocity + Vector3.new(0, 18, 0)
            lastProgress = os.clock()
            State.Status = "Ajustando voo para sair do obstaculo"
        end
        task.wait(0.05)
    end

    if not State.Running or not State.Mining then
        stopFlight()
        return false
    end

    if reached then
        bv.Velocity = Vector3.zero
        bg.CFrame = CFrame.new(root.Position) * targetRotation
        State.Status = "Chegou e ficou estabilizado no ponto " .. tostring(State.PointIndex)
        return true
    end

    bv.Velocity = Vector3.zero
    State.Status = "Nao alcancei o destino; confira as coordenadas"
    warn("[XLZ] Falha no voo. Atual:", root.Position, "Alvo:", targetPosition)
    return false
end

local function getOreKey(prompt, stones)
    local current = prompt and prompt.Parent
    local nearestModel = nil
    while current and current ~= stones do
        if current:IsA("Model") then
            nearestModel = current
            break
        end
        current = current.Parent
    end
    return nearestModel or prompt
end

local function findNearestMiningPrompt()
    if not MineFolder then return nil end
    local stones = MineFolder:FindFirstChild("Pedras")
    if not stones then return nil end
    local _, root = getHumanoidRoot()
    if not root then return nil end

    local bestPrompt, bestDistance = nil, math.huge
    local now = os.clock()
    for _, item in ipairs(stones:GetDescendants()) do
        if isMiningPrompt(item) and item.Enabled then
            local part = getPromptPart(item)
            local oreKey = getOreKey(item, stones)
            local last = State.LastOre[oreKey] or -math.huge
            if part and now - last >= State.OreCooldown then
                local distance = (part.Position - root.Position).Magnitude
                if distance < bestDistance then
                    bestPrompt, bestDistance = item, distance
                end
            end
        end
    end
    return bestPrompt, bestDistance
end

local function holdMiningPrompt(prompt)
    if not prompt or not prompt.Parent then return false end

    local began = false
    local completedFullHold = false
    local ok, err = pcall(function()
        prompt:InputHoldBegin()
        began = true

        -- Garante pelo menos 16 segundos reais de retenção.
        -- Se o próprio prompt exigir mais tempo, respeita o HoldDuration dele.
        local required = math.max(State.HoldTime, tonumber(prompt.HoldDuration) or 0)
        local started = os.clock()
        local lastStatusUpdate = 0

        while os.clock() - started < required do
            -- Se o jogador desligar a mineração, libera o botão imediatamente.
            if not State.Running or not State.Mining then
                break
            end
            if not prompt.Parent then
                break
            end

            local elapsed = os.clock() - started
            if elapsed - lastStatusUpdate >= 0.5 then
                State.Status = "Segurando mineracao: "
                    .. tostring(math.min(math.floor(elapsed), required))
                    .. "/" .. tostring(required) .. " segundos"
                lastStatusUpdate = elapsed
            end

            task.wait(0.05)
        end

        completedFullHold = (os.clock() - started) >= required
    end)

    if began then
        pcall(function()
            prompt:InputHoldEnd()
        end)
    end

    if not ok then
        warn("[PRIME X] Erro durante a retencao do prompt: " .. tostring(err))
        return false
    end

    -- Não contar como minério coletado se a retenção foi interrompida antes de 16s.
    return began and completedFullHold and State.Running and State.Mining
end

local function pressionarTecla1ParaEquiparPicareta()
    -- Depois da venda, pressiona 1 para selecionar o primeiro slot.
    local inputManager = game:GetService("VirtualInputManager")
    local ok, err = pcall(function()
        inputManager:SendKeyEvent(true, Enum.KeyCode.One, false, game)
        task.wait(0.08)
        inputManager:SendKeyEvent(false, Enum.KeyCode.One, false, game)
    end)
    if not ok then
        warn("[XLZ] Nao foi possivel pressionar 1 para equipar a picareta: " .. tostring(err))
        return false
    end
    task.wait(0.25)
    return true
end

local function activatePickaxe()
    -- Depois da venda, apenas pressiona 1 para selecionar a picareta.
    -- Nao procura, caminha ate ela nem interage com prompt algum.
    State.Status = "Selecionando picareta pelo slot 1"
    return pressionarTecla1ParaEquiparPicareta()
end

local function findMiningPromptAtPoint(center, radius)
    if not MineFolder then return nil end
    local stones = MineFolder:FindFirstChild("Pedras")
    if not stones then return nil end
    local bestPrompt, bestDistance = nil, radius or 18
    local now = os.clock()
    for _, item in ipairs(stones:GetDescendants()) do
        if isMiningPrompt(item) and item.Enabled then
            local part = getPromptPart(item)
            local key = getOreKey(item, stones)
            local last = State.LastOre[key] or -math.huge
            if part and now - last >= State.OreCooldown then
                local distance = horizontalDistance(part.Position, center)
                if distance <= bestDistance then
                    bestPrompt, bestDistance = item, distance
                end
            end
        end
    end
    return bestPrompt
end

local player = Player

local CONFIG = {
	-- Coordenadas de venda ficam somente na configuracao interna; nao aparecem no painel.
	TextoPromptAlvo = "vender minérios",
	TituloMenuAlvo = "companhia de mineração",
	CoordenadasCelular = {
		{ x = 314, y = 278 }, -- 1o Vender (500)
		{ x = 393, y = 280 }, -- 2o Vender (750)
		{ x = 459, y = 277 }, -- 3o Vender (1K)
		{ x = 524, y = 278 }, -- 4o Vender (6K)
		{ x = 590, y = 277 }, -- 5o Vender (25K)
	},
	CoordenadaFecharX = { x = 639, y = 143 },
	IntervaloCliqueVender = 1.0, -- intervalo entre cliques em "Vender"
	TempoExtraSegurar = 0.55, -- +0.5s (metade de 1s) extra segurando para abrir a venda
	TempoMaximoSegurando = 2.2,
	TempoEsperaMenu = 0.35,
	RaioDetectarCarro = 300,
	PosicaoVenda = Vector3.new(2933.27, 4.13, 3183.48),
	AlturaLevantadaTp = 18,
	EsperaCarregarMapa = 0.35, -- valor original: tempo antes de sair do carro ao voltar para a mina
	PosicaoRetorno = Vector3.new(386.17, 5.08, 2121.79),
	VelocidadeAproximacaoNpc = 18,
	DistanciaParadaNpc = 3.5,
}

local function obterPersonagem()
	local character = player.Character or player.CharacterAdded:Wait()
	local hrp = character:FindFirstChild("HumanoidRootPart")
	local humanoid = character:FindFirstChildOfClass("Humanoid")
	return character, hrp, humanoid
end

local function obterBasePartDoPrompt(prompt)
	if not prompt or not prompt.Parent then
		return nil
	end

	local pai = prompt.Parent
	if pai:IsA("BasePart") then
		return pai
	elseif pai:IsA("Attachment") and pai.Parent and pai.Parent:IsA("BasePart") then
		return pai.Parent
	elseif pai:IsA("Model") then
		return pai.PrimaryPart or pai:FindFirstChildWhichIsA("BasePart", true)
	end

	return nil
end

local function promptEhDeVenderMinerios(prompt)
	if not prompt or not prompt:IsA("ProximityPrompt") then
		return false
	end

	local acao = string.lower(prompt.ActionText or "")
	local objeto = string.lower(prompt.ObjectText or "")
	local nomePrompt = string.lower(prompt.Name or "")
	local nomePai = prompt.Parent and string.lower(prompt.Parent.Name) or ""
	local nomeAvo = (prompt.Parent and prompt.Parent.Parent) and string.lower(prompt.Parent.Parent.Name) or ""

	return string.find(acao, CONFIG.TextoPromptAlvo, 1, true)
		or string.find(objeto, CONFIG.TextoPromptAlvo, 1, true)
		or string.find(nomePrompt, "vender", 1, true)
		or string.find(nomePai, "vender", 1, true)
		or string.find(nomePai, "miner", 1, true)
		or string.find(nomeAvo, "vender", 1, true)
		or string.find(nomeAvo, "miner", 1, true)
end

local function encontrarPromptNpcVenda()
	for _, obj in ipairs(workspace:GetDescendants()) do
		if obj:IsA("ProximityPrompt") and promptEhDeVenderMinerios(obj) then
			local parte = obterBasePartDoPrompt(obj)
			if parte and parte:IsDescendantOf(workspace) then
				return obj, parte
			end
		end
	end
	return nil, nil
end

local function modeloPertenceAoJogador(modelo)
	if not modelo or not modelo:IsA("Model") then
		return false
	end

	local nomeJogador = string.lower(player.Name)
	local displayJogador = string.lower(player.DisplayName or "")
	local userIdStr = tostring(player.UserId)

	local function valorEhDoJogador(val)
		if val == nil then
			return false
		end
		if typeof(val) == "Instance" then
			return val == player or val == player.Character
		end
		local s = string.lower(tostring(val))
		return s == nomeJogador
			or (displayJogador ~= "" and s == displayJogador)
			or s == userIdStr
			or string.find(s, nomeJogador, 1, true) ~= nil
			or string.find(s, userIdStr, 1, true) ~= nil
	end

	for chave, valor in pairs(modelo:GetAttributes()) do
		local chaveLower = string.lower(tostring(chave))
		if string.find(chaveLower, "owner", 1, true)
			or string.find(chaveLower, "dono", 1, true)
			or string.find(chaveLower, "player", 1, true)
			or string.find(chaveLower, "user", 1, true)
			or string.find(chaveLower, "driver", 1, true)
			or string.find(chaveLower, "motorista", 1, true)
		then
			if valorEhDoJogador(valor) then
				return true
			end
		end
	end

	for _, desc in ipairs(modelo:GetDescendants()) do
		if desc:IsA("ObjectValue") or desc:IsA("StringValue") or desc:IsA("IntValue") or desc:IsA("NumberValue") then
			local n = string.lower(desc.Name)
			if string.find(n, "owner", 1, true)
				or string.find(n, "dono", 1, true)
				or string.find(n, "player", 1, true)
				or string.find(n, "user", 1, true)
				or string.find(n, "driver", 1, true)
			then
				if valorEhDoJogador(desc.Value) then
					return true
				end
			end
		elseif desc:IsA("Seat") or desc:IsA("VehicleSeat") then
			if desc.Occupant and desc.Occupant.Parent == player.Character then
				return true
			end
		end
	end

	local nomeModelo = string.lower(modelo.Name)
	if string.find(nomeModelo, nomeJogador, 1, true) or string.find(nomeModelo, userIdStr, 1, true) then
		return true
	end

	return false
end

local function encontrarMeuCarroPerto()
	local _, hrp = obterPersonagem()
	if not hrp then
		return nil, nil
	end

	local melhorCarro = nil
	local melhorAssento = nil
	local menorDist = CONFIG.RaioDetectarCarro

	for _, obj in ipairs(workspace:GetDescendants()) do
		if obj:IsA("VehicleSeat") or obj:IsA("Seat") then
			local modelo = obj:FindFirstAncestorOfClass("Model")
			if modelo and modelo ~= player.Character and modeloPertenceAoJogador(modelo) then
				if not obj.Occupant or obj.Occupant.Parent == player.Character then
					local dist = (obj.Position - hrp.Position).Magnitude
					if dist <= menorDist then
						menorDist = dist
						melhorCarro = modelo
						melhorAssento = obj
					end
				end
			end
		end
	end

	return melhorCarro, melhorAssento
end

local function entrarNoCarro(carro, assento)
	local character, hrp, humanoid = obterPersonagem()
	if not character or not hrp or not humanoid or not carro or not assento then
		return false
	end

	if humanoid.SeatPart == assento then
		return true
	end

	character:PivotTo(assento.CFrame * CFrame.new(0, 1.5, 0))
	pcall(function()
		assento:Sit(humanoid)
	end)

	for _ = 1, 15 do
		if humanoid.SeatPart and humanoid.SeatPart:IsDescendantOf(carro) then
			return true
		end
		character:PivotTo(assento.CFrame * CFrame.new(0, 1.2, 0))
		task.wait(0.03)
	end

	return humanoid.SeatPart ~= nil and humanoid.SeatPart:IsDescendantOf(carro)
end

local function sairDoCarro()
	local character, hrp, humanoid = obterPersonagem()
	if not character or not hrp or not humanoid then
		return
	end

	humanoid.Sit = false
	if humanoid.SeatPart then
		pcall(function()
			humanoid.SeatPart.Occupant = nil
		end)
	end
	task.wait(0.03)
	character:PivotTo(hrp.CFrame * CFrame.new(0, 2.5, -3.5))
end

-- Calcula uma altura segura para o carro na volta à mina.
-- Usa o bounding box do modelo e um raycast que considera apenas superfícies colidiveis.
local function calcularDestinoSeguroDoCarro(carro, cfDestino)
	if not carro or not carro.Parent then
		return cfDestino
	end

	local ok, pivotAtual, boxCFrame, boxSize = pcall(function()
		local pivot = carro:GetPivot()
		local box, size = carro:GetBoundingBox()
		return pivot, box, size
	end)
	if not ok or not pivotAtual or not boxCFrame or not boxSize then
		return cfDestino
	end

	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = {carro, player.Character}
	params.RespectCanCollide = true

	local origem = Vector3.new(cfDestino.Position.X, cfDestino.Position.Y + 250, cfDestino.Position.Z)
	local resultado = workspace:Raycast(origem, Vector3.new(0, -500, 0), params)
	if not resultado then
		-- Se nao houver superficie detectavel, conserva a altura original configurada.
		return cfDestino
	end

	local offsetBoundingBox = pivotAtual:ToObjectSpace(boxCFrame)
	local novoPivot = CFrame.new(cfDestino.Position) * cfDestino.Rotation
	local novoBox = novoPivot * offsetBoundingBox
	local parteInferior = novoBox.Position.Y - (boxSize.Y * 0.5)
	local folgaDoChao = 1.25
	local ajusteY = (resultado.Position.Y + folgaDoChao) - parteInferior

	return novoPivot + Vector3.new(0, ajusteY, 0)
end

local function zerarVelocidadeDoCarro(carro)
	if not carro or not carro.Parent then return end
	for _, obj in ipairs(carro:GetDescendants()) do
		if obj:IsA("BasePart") then
			pcall(function()
				obj.AssemblyLinearVelocity = Vector3.zero
				obj.AssemblyAngularVelocity = Vector3.zero
			end)
		end
	end
end

local function teleporteLivre(cfDestino, carro, ajustarAoSolo)
	local character, hrp = obterPersonagem()
	if not character or not hrp then
		return false
	end

	if carro and carro.Parent then
		-- Mantem o personagem na mesma posicao relativa ao pivot real do modelo,
		-- sem depender da primeira BasePart encontrada.
		local pivotAntes = carro:GetPivot()
		local offsetPersonagem = pivotAntes:ToObjectSpace(character:GetPivot())
		local destinoFinal = cfDestino
		if ajustarAoSolo then
			destinoFinal = calcularDestinoSeguroDoCarro(carro, cfDestino)
		end

		carro:PivotTo(destinoFinal)
		zerarVelocidadeDoCarro(carro)
		RunService.Heartbeat:Wait()
		zerarVelocidadeDoCarro(carro)
		character:PivotTo(carro:GetPivot() * offsetPersonagem)
	else
		character:PivotTo(cfDestino)
	end

	return true
end

local function voarDevagarAteNpc(parteNpc)
	local character, hrp = obterPersonagem()
	if not character or not hrp or not parteNpc or not parteNpc.Parent then
		return false
	end

	local inicio = os.clock()
	local maxDuracao = 6.0

	while (os.clock() - inicio) < maxDuracao do
		character, hrp = obterPersonagem()
		if not character or not hrp or not parteNpc.Parent then
			return false
		end

		local alvoPos = parteNpc.Position
		local vetorAteNpc = alvoPos - hrp.Position
		local distancia = vetorAteNpc.Magnitude

		if distancia <= CONFIG.DistanciaParadaNpc then
			hrp.AssemblyLinearVelocity = Vector3.zero
			hrp.AssemblyAngularVelocity = Vector3.zero
			hrp.CFrame = CFrame.lookAt(hrp.Position, Vector3.new(alvoPos.X, hrp.Position.Y, alvoPos.Z))
			return true
		end

		local dt = RunService.Heartbeat:Wait()
		local passo = math.min(distancia - CONFIG.DistanciaParadaNpc * 0.5, CONFIG.VelocidadeAproximacaoNpc * dt)
		if passo > 0 then
			local direcao = vetorAteNpc.Unit
			local novaPos = hrp.Position + (direcao * passo)
			hrp.AssemblyLinearVelocity = Vector3.zero
			hrp.AssemblyAngularVelocity = Vector3.zero
			character:PivotTo(CFrame.lookAt(novaPos, Vector3.new(alvoPos.X, hrp.Position.Y, alvoPos.Z)))
		end
	end

	return true
end

local function segurarAteAbrirMenuVenda(prompt, parteNpc)
    local _, hrp = obterPersonagem()
    if hrp and parteNpc and parteNpc.Parent then
        hrp.AssemblyLinearVelocity = Vector3.zero
        hrp.AssemblyAngularVelocity = Vector3.zero
        hrp.CFrame = CFrame.lookAt(
            hrp.Position,
            Vector3.new(parteNpc.Position.X, hrp.Position.Y, parteNpc.Position.Z)
        )
    end

    -- Enquadra o vendedor antes de abrir o menu; a camera superior volta no retorno.
    if parteNpc and parteNpc.Parent then
        enquadrarCameraNoNpc(parteNpc)
    end

    -- Aguarda o personagem estabilizar diante do vendedor.
    task.wait(0.5)

    if not prompt or not prompt.Parent or not prompt.Enabled then
        warn("[PRIME X MOBILE] Prompt do vendedor indisponivel.")
        return false
    end

    local holdDuracao = math.max(tonumber(prompt.HoldDuration) or 0, 0.6)
    local tempoSegurar = holdDuracao + 0.7

    -- Uma interação direta, sem procurar textos, nomes ou elementos do menu.
    local iniciou = false
    local ok = pcall(function()
        prompt:InputHoldBegin()
        iniciou = true
    end)

    if iniciou then
        task.wait(tempoSegurar)
        pcall(function()
            prompt:InputHoldEnd()
        end)
        task.wait(1.0)
        return true
    end

    -- Alternativa caso o InputHoldBegin não esteja disponível no executor.
    if typeof(fireproximityprompt) == "function" then
        local disparou = pcall(function()
            fireproximityprompt(prompt, holdDuracao)
        end)
        if disparou then
            task.wait(1.0)
            return true
        end
    end

    warn("[PRIME X MOBILE] Nao foi possivel interagir com o prompt do vendedor.")
    return false
end

-- Toque/clique nas coordenadas da tela mobile.
local function clicarCoordenada(x, y)
    local okDown = pcall(function()
        VirtualInputManager:SendMouseButtonEvent(x, y, 0, true, game, 0)
    end)
    task.wait(0.08)
    local okUp = pcall(function()
        VirtualInputManager:SendMouseButtonEvent(x, y, 0, false, game, 0)
    end)
    if not okDown or not okUp then
        warn("[PRIME X MOBILE] Nao foi possivel tocar na coordenada.")
        return false
    end
    return true
end

local function executarVendaERetorno()
    -- Suspende a camera superior durante todo o trajeto e a venda.
    pararCameraMineracao(true)
	local character, hrp = obterPersonagem()
	if not character or not hrp then
		warn("Personagem ou HumanoidRootPart não encontrado.")
        voltarCameraSuperior()
		return false
	end

	local offsetAltura = Vector3.new(0, CONFIG.AlturaLevantadaTp, 0)
	local destinoVendaLevantado = CFrame.new(CONFIG.PosicaoVenda + offsetAltura)
	local destinoRetornoLevantado = CFrame.new(CONFIG.PosicaoRetorno + offsetAltura)

	local carro, assento = encontrarMeuCarroPerto()
	if not carro or not assento then
		warn("Seu carro não foi encontrado no raio de " .. CONFIG.RaioDetectarCarro .. " studs.")
        voltarCameraSuperior()
		return false
	end

	if not entrarNoCarro(carro, assento) then
		warn("Não foi possível sentar no seu carro.")
        voltarCameraSuperior()
		return false
	end

    -- Aguarda um segundo sentado antes de mover o veiculo para a venda.
    task.wait(1)
	teleporteLivre(destinoVendaLevantado, carro, false)
	task.wait(2)

	sairDoCarro()
	task.wait(0.1)

	local prompt, parteNpc = encontrarPromptNpcVenda()
	if not prompt or not parteNpc then
		warn("ProximityPrompt de 'Vender Minérios' não encontrado após sair do carro.")
		entrarNoCarro(carro, assento)
		task.wait(0.05)
		teleporteLivre(destinoRetornoLevantado, carro, true)
		task.wait(CONFIG.EsperaCarregarMapa)
		sairDoCarro()
		task.wait(0.1)
        voltarCameraSuperior()
		return false
	end

	local chegouNoNpc = voarDevagarAteNpc(parteNpc)
    if not chegouNoNpc then
        warn("[PRIME X] Nao foi possivel chegar ao vendedor; venda cancelada.")
        entrarNoCarro(carro, assento)
        task.wait(0.05)
        teleporteLivre(destinoRetornoLevantado, carro, true)
        task.wait(CONFIG.EsperaCarregarMapa)
        sairDoCarro()
        task.wait(0.1)
        voltarCameraSuperior()
        return false
    end
	task.wait(0.05)

	local menuIniciado = segurarAteAbrirMenuVenda(prompt, parteNpc)
    local vendaExecutada = menuIniciado
    if menuIniciado then
        -- Pequena folga para o painel de venda terminar de abrir no mobile.
        task.wait(0.5)

        local coordenadasVenda = CONFIG.CoordenadasCelular
        local coordenadaFechar = CONFIG.CoordenadaFecharX

        -- Mantem os cinco toques originais, com intervalo entre eles.
        for i = 1, #coordenadasVenda do
            local coord = coordenadasVenda[i]
            if not clicarCoordenada(coord.x, coord.y) then
                vendaExecutada = false
            end
            task.wait(CONFIG.IntervaloCliqueVender)
        end

        if coordenadaFechar then
            if not clicarCoordenada(coordenadaFechar.x, coordenadaFechar.y) then
                vendaExecutada = false
            end
            task.wait(0.3)
        end
    else
        warn("[PRIME X MOBILE] Venda ignorada porque a interacao com o vendedor falhou.")
    end

	entrarNoCarro(carro, assento)
	task.wait(0.05)
	teleporteLivre(destinoRetornoLevantado, carro, true)
	task.wait(CONFIG.EsperaCarregarMapa)
	sairDoCarro()
	task.wait(0.1)
    voltarCameraSuperior()
    return vendaExecutada
end

local function miningLoop()
    iniciarCameraSuperior()
    -- Ao ativar, exige que a picareta ja esteja na mao.
    -- Depois de cada venda, pressiona 1; nao procura nem pega ferramenta.
    while State.Running and State.Mining do
        for index, pointCFrame in ipairs(Points) do
            if not State.Running or not State.Mining then break end
            State.PointIndex = index
            State.Status = "Voando para posicao " .. index .. " de " .. #Points
            if not walkTo(pointCFrame) then
                task.wait(0.2)
                break
            end

            -- Fica estabilizado no ponto e espera o prompt de mineracao aparecer.
            local prompt, part
            State.Status = "No ponto " .. index .. "; procurando minerio"
            while State.Running and State.Mining and not prompt do
                prompt = findMiningPromptAtPoint(pointCFrame.Position, 35)
                if prompt then
                    part = getPromptPart(prompt)
                    if not part or not prompt.Enabled then
                        prompt, part = nil, nil
                    end
                end
                if not prompt then
                    holdPosition(pointCFrame.Rotation)
                    State.Status = "Aguardando minerio/prompt aparecer no ponto " .. index
                    task.wait(0.5)
                end
            end
            if not State.Running or not State.Mining then break end

            -- Voa ate uma posicao lateral proxima da pedra; continua ajustando
            -- ate entrar no alcance configurado do ProximityPrompt.
            local _, root = getHumanoidRoot()
            local activationDistance = prompt.MaxActivationDistance or 6
            local away = Vector3.new(root.Position.X - part.Position.X, 0, root.Position.Z - part.Position.Z)
            if away.Magnitude < 0.05 then
                away = Vector3.new(pointCFrame.LookVector.X, 0, pointCFrame.LookVector.Z)
            end
            if away.Magnitude < 0.05 then away = Vector3.new(0, 0, 1) end
            away = away.Unit

            local safeDistance = math.max(1.5, math.min(3.0, activationDistance * 0.55))
            local approachPosition = part.Position + away * safeDistance + Vector3.new(0, 1.5, 0)
            local approachCFrame = CFrame.new(approachPosition) * pointCFrame.Rotation
            State.Status = "Aproximando ate o botao Minerar aparecer"
            if not walkTo(approachCFrame, prompt) then
                State.Status = "Falha ao aproximar do minerio"
                task.wait(0.5)
                break
            end

            -- Espera no local ate o prompt estar ativo e dentro da distancia real.
            local ready = false
            while State.Running and State.Mining and prompt and prompt.Parent do
                _, root = getHumanoidRoot()
                part = getPromptPart(prompt)
                if not part then break end
                local distance = (root.Position - part.Position).Magnitude
                local maxDistance = prompt.MaxActivationDistance or 6
                -- PromptShown confirma que o botao E realmente apareceu na tela.
                -- Assim que aparecer, para o voo na posicao atual e inicia a retencao.
                if prompt.Enabled and State.VisiblePrompts[prompt] then
                    ready = true
                    holdPosition(pointCFrame.Rotation)
                    break
                end

                -- Se ja esta no alcance, fica totalmente parado e espera o
                -- evento visual do prompt. Nao continua se mexendo por cima da pedra.
                if distance <= maxDistance then
                    holdPosition(pointCFrame.Rotation)
                    State.Status = "No alcance; esperando o botao E aparecer"
                    task.wait(0.05)
                else
                    local dir = Vector3.new(root.Position.X - part.Position.X, 0, root.Position.Z - part.Position.Z)
                    if dir.Magnitude < 0.05 then dir = Vector3.new(0, 0, 1) end
                    dir = dir.Unit
                    local nextPos = part.Position + dir * math.max(1.25, maxDistance * 0.45) + Vector3.new(0, 1.5, 0)
                    State.Status = "Aproximando ate o botao E aparecer"
                    walkTo(CFrame.new(nextPos) * pointCFrame.Rotation)
                end
            end

            if ready and State.Running and State.Mining then
                holdPosition(pointCFrame.Rotation)
                State.Status = "Botao E apareceu; segurando por 16 segundos"
                local ok = holdMiningPrompt(prompt)
                if ok then
                    local stones = MineFolder and MineFolder:FindFirstChild("Pedras")
                    local key = getOreKey(prompt, stones)
                    State.LastOre[key] = os.clock()
                    MineriosDesdeVenda += 1
                    State.Status = "Minerio concluido (" .. MineriosDesdeVenda .. "/" .. ORES_POR_VENDA .. "); cooldown de 20s"

                    if MineriosDesdeVenda >= ORES_POR_VENDA and State.Running and State.Mining then
                        State.Status = "9 minerios coletados; iniciando venda"
                        stopFlight()
                        local vendaConcluida = executarVendaERetorno()
                        if vendaConcluida then
                            MineriosDesdeVenda = 0
                        else
                            State.Status = "Venda nao confirmada; contador preservado"
                        end
                        if State.Running and State.Mining then
                            refreshCharacter()
                            State.Status = "Venda concluida; pressionando 1 para equipar a picareta"
                            if not activatePickaxe() then
                                State.Status = "Nao foi possivel pressionar 1 apos a venda"
                                task.wait(0.5)
                            else
                                State.Status = "Tecla 1 pressionada; retomando mineracao"
                            end
                        end
                    end
                else
                    State.Status = "Retencao interrompida antes de completar 16 segundos; minerio nao contado"
                    task.wait(0.5)
                end
            else
                State.Status = "Prompt indisponivel; permanecendo no ponto"
            end

            holdPosition(pointCFrame.Rotation)
            task.wait(0.4)
        end
    end
    stopFlight()
    pararCameraMineracao(true)
    SavedCameraType, SavedCameraSubject = nil, nil
    SavedMinZoom, SavedMaxZoom = nil, nil
    State.Status = "Mineracao desligada"
end

-- A bolinha mostra o contador e controla o inicio/pausa do minerador.
local function atualizarMineradorUI()
    CounterBadge.Text = tostring(MineriosDesdeVenda) .. "/" .. tostring(ORES_POR_VENDA)
    orbStroke.Color = State.Mining and Color3.fromRGB(120, 120, 120) or EDGE
end

alternarMinerador = function()
    if not State.Running then return end

    if not State.Mining then
        -- Mantem a regra original: a picareta precisa estar equipada ao iniciar.
        if not hasEquippedPickaxe() then
            State.Status = "Equipe a picareta antes de iniciar"
            warn("[PRIME X] Equipe a picareta antes de iniciar a mineracao.")
            atualizarMineradorUI()
            return
        end
        State.Mining = true
        State.Status = "Mineracao iniciada"
        task.spawn(miningLoop)
    else
        State.Mining = false
        stopFlight()
        pararCameraMineracao(true)
        SavedCameraType, SavedCameraSubject = nil, nil
        SavedMinZoom, SavedMaxZoom = nil, nil
        State.Status = "Mineracao pausada"
    end

    atualizarMineradorUI()
end

task.spawn(function()
    while Gui.Parent and State.Running do
        atualizarMineradorUI()
        task.wait(0.25)
    end
end)

print("PRIME X AUTO MINERADOR carregado!")
