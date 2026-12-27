--[[ 67 HUB UI - pode copiar ]]
local GENV = getgenv()

if not GENV.Hub67 then
    local CONFIG = {
        farm=false, bring=true, megaFast=false, megaRange=300,
        velocidade=300, evitarAgua=true, autoReset=true, killsAlvo=10,
        raid=false, hiperFast=true, raidRaio=700, raidDano=1,
        hitbox=true, hitboxEscala=1.3, raidBolas=true,
        pvp=false, pvpDist=9, pvpDodge=true, pvpSkills=false, noClip=false,
        autoPlayers=false, playersDist=9, playersLock=true, invis=false, tremor=false,
        autoFruit=false, fruitEspera=20, fruitHop=true, autoChest=false,
        chestRaio=math.huge, mahoraga=false,
        aimbot=false, aimParede=false, aimSegurar=false, aimLock=true,
        aimAlvos="mobs", aimFov=80, aimParte="Head", aimSuave=0.35, aimPredicao=0.08,
    }
    local function nada(nome) return function(...) print("[67 UI] botao:", nome, ...) end end
    GENV.Hub67 = {
        CONFIG = CONFIG, VERSAO = "v64", sea = "sea1",
        status = { Text = "UI sozinha - sem funcoes ainda" },
        estado = { quest = nil, abates = 0, alvo = 10, desde = 0 },
        api = {
            farm=nada("farm"), raid=nada("raid"), hiper=nada("hiper"),
            pvp=nada("pvp"), chest=nada("chest"), fruit=nada("fruit"),
            players=nada("players"), mahoraga=nada("mahoraga"),
            aimbot=nada("aimbot"), mega=nada("mega"), pararTudo=nada("pararTudo"),
        },
        removerBring=nada("removerBring"), raidBater=function() return 0 end,
        trocarServidor=nada("trocarServidor"), currentQuest=function() return nil end,
        level=function() return 1 end, questShown=function() return false end,
        forcarStart=nada("forcarStart"), garantirLista=nada("garantirLista"),
        getLista=function() return {} end, getFrutas=function() return 0 end,
        zerarFrutas=nada("zerarFrutas"), soltarAlvoAim=nada("soltarAlvoAim"),
        restaurarHitbox=nada("restaurarHitbox"),
    }
end

local H = GENV.Hub67
local CONFIG, api, VERSAO, sea = H.CONFIG, H.api, H.VERSAO, H.sea
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local player = Players.LocalPlayer

local PARTS = { "Head", "UpperTorso", "LowerTorso", "RightUpperArm", "LeftUpperArm", "RightLowerLeg", "LeftLowerLeg", "RightHand", "LeftHand" }
local VEL_PASSOS = { 300, 275, 250 }
local PREDICAO_PASSOS = { 0, 0.05, 0.08, 0.12, 0.2 }
local RAIO_PASSOS = { 400, 700, 1100, 1500, 2200 }
local ESCALA_PASSOS = { 1.15, 1.3, 1.6, 2 }
local BUSCA_PASSOS = { 600, 1500, 4000, math.huge }
local DIST_PLAYER_PASSOS = { 6, 9, 14, 20, 30 }
local MEGA_PASSOS = { 150, 300, 500, 800, 1200, 2000, 4000 }
local ESPERA_FRUTA_PASSOS = { 8, 15, 25, 40, 60 }
local KILLS_PASSOS = { 3, 5, 8, 10 }

local WHITE  = Color3.fromRGB(255, 255, 255)
local CINZA  = Color3.fromRGB(150, 150, 150)
local CARTAO = Color3.fromRGB(12, 12, 14)
local FUNDO  = Color3.fromRGB(3, 3, 4)
local VERDE  = Color3.fromRGB(45, 205, 115)
local ALERTA = Color3.fromRGB(240, 200, 40)
local ROXO   = Color3.fromRGB(170, 0, 255)

local gui, janela, icone, status, paginas, abas = nil, nil, nil, nil, {}, {}
local pintores = {}
local bRaidBtn, bHiperBtn, bDistPlayer, bRaioBtn, bMegaRange = nil, nil, nil, nil, nil
local bFrutasBtn, bEsperaFruta, bKillsBtn = nil, nil, nil

local function parentSeguro()
    local ok, hui = pcall(function() return gethui() end)
    if ok and hui then return hui end
    local ok2, cg = pcall(function() return game:GetService("CoreGui") end)
    if ok2 and cg then
        local ok3 = pcall(function() cg.Name = cg.Name end)
        if ok3 then return cg end
    end
    return player:WaitForChild("PlayerGui")
end

local function make(classe, props, pai)
    local o = Instance.new(classe)
    for k, v in pairs(props or {}) do
        if k ~= "Parent" then o[k] = v end
    end
    if pai then o.Parent = pai end
    return o
end

local function criarInterface()
    gui = make("ScreenGui", { Name = "Hub67" .. VERSAO, ResetOnSpawn = false, IgnoreGuiInset = true, DisplayOrder = 9999, ZIndexBehavior = Enum.ZIndexBehavior.Sibling })
    gui.Parent = parentSeguro()
    icone = make("TextButton", { Size = UDim2.fromOffset(64, 64), Position = UDim2.new(1, -84, 0.5, -32), BackgroundColor3 = FUNDO, Text = "67", TextColor3 = WHITE, Font = Enum.Font.GothamBlack, TextSize = 26, BorderSizePixel = 0, AutoButtonColor = false }, gui)
    make("UICorner", { CornerRadius = UDim.new(0, 12) }, icone)
    make("UIStroke", { Color = WHITE, Thickness = 1.5, Transparency = 0.55 }, icone)
    janela = make("Frame", { Size = UDim2.fromOffset(384, 486), Position = UDim2.new(0.5, -192, 0.5, -243), BackgroundColor3 = FUNDO, BorderSizePixel = 0, Visible = false }, gui)
    make("UICorner", { CornerRadius = UDim.new(0, 14) }, janela)
    make("UIStroke", { Color = WHITE, Thickness = 1.4, Transparency = 0.5 }, janela)
    local barra = make("Frame", { Size = UDim2.new(1, 0, 0, 30), BackgroundColor3 = CARTAO, BorderSizePixel = 0 }, janela)
    make("UICorner", { CornerRadius = UDim.new(0, 14) }, barra)
    make("Frame", { Size = UDim2.new(1, 0, 0, 14), Position = UDim2.new(0, 0, 1, -14), BackgroundColor3 = CARTAO, BorderSizePixel = 0 }, barra)
    make("TextLabel", { Size = UDim2.fromOffset(46, 30), Position = UDim2.fromOffset(10, 0), BackgroundTransparency = 1, Text = "67", TextColor3 = WHITE, Font = Enum.Font.GothamBlack, TextSize = 20 }, barra)
    make("TextLabel", { Size = UDim2.new(1, -140, 0, 30), Position = UDim2.fromOffset(58, 0), BackgroundTransparency = 1, Text = ("HUB %s [%s]"):format(VERSAO, sea), TextColor3 = WHITE, Font = Enum.Font.GothamBold, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left }, barra)
    local fechar = make("TextButton", { Size = UDim2.fromOffset(26, 26), Position = UDim2.new(1, -32, 0, 2), BackgroundTransparency = 1, Text = "X", TextColor3 = WHITE, Font = Enum.Font.GothamBold, TextSize = 13 }, barra)
    fechar.MouseButton1Click:Connect(function() janela.Visible = false end)
    local arrastando, inicio = false, nil
    barra.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            arrastando = true
            inicio = i.Position - janela.AbsolutePosition
        end
    end)
    UIS.InputChanged:Connect(function(i)
        if not arrastando then return end
        if i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch then
            janela.Position = UDim2.fromOffset(i.Position.X - inicio.X, i.Position.Y - inicio.Y)
        end
    end)
    UIS.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then arrastando = false end
    end)
    icone.MouseButton1Click:Connect(function()
        janela.Visible = not janela.Visible
        if janela.Visible then for _, p in ipairs(pintores) do pcall(p) end end
    end)
    local lado = make("Frame", { Size = UDim2.new(0, 84, 1, -56), Position = UDim2.fromOffset(6, 36), BackgroundTransparency = 1 }, janela)
    local areaPaginas = make("Frame", { Size = UDim2.new(1, -100, 1, -62), Position = UDim2.fromOffset(94, 36), BackgroundTransparency = 1 }, janela)
    status = make("TextLabel", { Size = UDim2.new(1, -12, 0, 20), Position = UDim2.new(0, 6, 1, -24), BackgroundTransparency = 1, Text = "pronto", TextColor3 = CINZA, Font = Enum.Font.Gotham, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left }, janela)
    for i, nome in ipairs({ "Farm", "Raid", "PvP", "Players", "Extras", "Misc", "Aim", "Parar" }) do
        local p = make("Frame", { Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1, Visible = false }, areaPaginas)
        paginas[nome] = p
        local b = make("TextButton", { Size = UDim2.new(1, 0, 0, 29), Position = UDim2.fromOffset(0, (i - 1) * 31), BackgroundColor3 = CARTAO, Text = nome, TextColor3 = CINZA, Font = Enum.Font.GothamBold, TextSize = 11, BorderSizePixel = 0 }, lado)
        make("UICorner", { CornerRadius = UDim.new(0, 7) }, b)
        abas[nome] = b
        b.MouseButton1Click:Connect(function()
            for n, pg in pairs(paginas) do pg.Visible = (n == nome) end
            for n, bb in pairs(abas) do
                bb.TextColor3 = (n == nome) and WHITE or CINZA
                bb.BackgroundColor3 = (n == nome) and Color3.fromRGB(30, 30, 34) or CARTAO
            end
        end)
    end
    paginas["Farm"].Visible = true
    abas["Farm"].TextColor3 = WHITE
    abas["Farm"].BackgroundColor3 = Color3.fromRGB(30, 30, 34)
end

local function switch(pagina, y, texto, getter, setter)
    local linha = make("Frame", { Size = UDim2.new(1, 0, 0, 30), Position = UDim2.fromOffset(0, y), BackgroundColor3 = CARTAO, BorderSizePixel = 0 }, pagina)
    make("UICorner", { CornerRadius = UDim.new(0, 7) }, linha)
    local lbl = make("TextLabel", { Size = UDim2.new(1, -52, 1, 0), Position = UDim2.fromOffset(8, 0), BackgroundTransparency = 1, Text = texto, TextColor3 = WHITE, Font = Enum.Font.Gotham, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left }, linha)
    local pill = make("TextButton", { Size = UDim2.fromOffset(38, 18), Position = UDim2.new(1, -46, 0.5, -9), BackgroundColor3 = Color3.fromRGB(40, 40, 44), Text = "", BorderSizePixel = 0 }, linha)
    make("UICorner", { CornerRadius = UDim.new(1, 0) }, pill)
    local function pintar()
        local on = getter() and true or false
        pill.BackgroundColor3 = on and VERDE or Color3.fromRGB(40, 40, 44)
        lbl.TextColor3 = on and WHITE or CINZA
    end
    table.insert(pintores, pintar)
    pintar()
    pill.MouseButton1Click:Connect(function()
        setter(not (getter() and true or false))
        pintar()
    end)
end

local function botao(pagina, y, texto, fn)
    local b = make("TextButton", { Size = UDim2.new(1, 0, 0, 30), Position = UDim2.fromOffset(0, y), BackgroundColor3 = CARTAO, Text = texto, TextColor3 = WHITE, Font = Enum.Font.GothamBold, TextSize = 11, BorderSizePixel = 0 }, pagina)
    make("UICorner", { CornerRadius = UDim.new(0, 7) }, b)
    b.MouseButton1Click:Connect(fn)
    return b
end

criarInterface()

local function pintarRaid()
    if bRaidBtn then
        bRaidBtn.Text = CONFIG.raid and "RAID LIGADO" or "LIGAR AUTO RAID"
        bRaidBtn.BackgroundColor3 = CONFIG.raid and VERDE or CARTAO
    end
    if bHiperBtn then
        bHiperBtn.Text = "HIPER FAST ATTACK: " .. (CONFIG.hiperFast and "ON" or "OFF")
        bHiperBtn.BackgroundColor3 = CONFIG.hiperFast and ROXO or CARTAO
    end
end

local pFarm = paginas["Farm"]
switch(pFarm, 0, "Auto farm quest", function() return CONFIG.farm end, function(v) CONFIG.farm = v api.farm(v) end)
switch(pFarm, 38, "Puxar mobs por nome", function() return CONFIG.bring end, function(v) CONFIG.bring = v end)
botao(pFarm, 76, "REMOVER BRING AGORA", function() H.removerBring() end)
switch(pFarm, 114, "Mega fast attack", function() return CONFIG.megaFast end, function(v) CONFIG.megaFast = v api.mega(v) end)
bMegaRange = botao(pFarm, 152, "ALCANCE MEGA: " .. CONFIG.megaRange, function()
    for i, v in ipairs(MEGA_PASSOS) do
        if v == CONFIG.megaRange then CONFIG.megaRange = MEGA_PASSOS[(i % #MEGA_PASSOS) + 1] bMegaRange.Text = "ALCANCE MEGA: " .. CONFIG.megaRange return end
    end
    CONFIG.megaRange = 300 bMegaRange.Text = "ALCANCE MEGA: 300"
end)
botao(pFarm, 190, "DIAGNOSTICO", function()
    H.garantirLista()
    H.status.Text = ("nivel %s | inimigos %d | quest %s | abates %d/%d"):format(tostring(H.level()), #H.getLista(), H.estado.quest and H.estado.quest.mob or "nenhuma", H.estado.abates, H.estado.alvo)
end)
botao(pFarm, 228, "FORCAR STARTQUEST", function()
    local q = H.estado.quest or H.currentQuest()
    if q then H.forcarStart(q) H.estado.quest = q H.estado.abates = 0 H.estado.alvo = CONFIG.killsAlvo H.estado.desde = os.clock() end
end)
botao(pFarm, 266, "VELOCIDADE: " .. CONFIG.velocidade, function()
    for i, v in ipairs(VEL_PASSOS) do if v == CONFIG.velocidade then CONFIG.velocidade = VEL_PASSOS[(i % #VEL_PASSOS) + 1] return end end
    CONFIG.velocidade = 300
end)
switch(pFarm, 304, "Evitar agua", function() return CONFIG.evitarAgua end, function(v) CONFIG.evitarAgua = v end)
switch(pFarm, 342, "Reset se nao der dano", function() return CONFIG.autoReset end, function(v) CONFIG.autoReset = v end)
bKillsBtn = botao(pFarm, 380, "ABATES PRA ENTREGAR: " .. CONFIG.killsAlvo, function()
    for i, v in ipairs(KILLS_PASSOS) do
        if v == CONFIG.killsAlvo then CONFIG.killsAlvo = KILLS_PASSOS[(i % #KILLS_PASSOS) + 1] bKillsBtn.Text = "ABATES PRA ENTREGAR: " .. CONFIG.killsAlvo if H.estado.quest then H.estado.alvo = CONFIG.killsAlvo end return end
    end
    CONFIG.killsAlvo = 10 bKillsBtn.Text = "ABATES PRA ENTREGAR: 10"
end)

local pRaid = paginas["Raid"]
bRaidBtn = botao(pRaid, 0, "LIGAR AUTO RAID", function() CONFIG.raid = not CONFIG.raid api.raid(CONFIG.raid) pintarRaid() end)
bHiperBtn = botao(pRaid, 40, "HIPER FAST ATTACK: ON", function() CONFIG.hiperFast = not CONFIG.hiperFast api.hiper(CONFIG.hiperFast) pintarRaid() end)
botao(pRaid, 80, "RAIO: " .. CONFIG.raidRaio, function()
    for i, v in ipairs(RAIO_PASSOS) do if v == CONFIG.raidRaio then CONFIG.raidRaio = RAIO_PASSOS[(i % #RAIO_PASSOS) + 1] return end end
    CONFIG.raidRaio = 700
end)
botao(pRaid, 118, "DANO: " .. CONFIG.raidDano, function()
    local op = { 0.0001, 0.5, 1, 2, 5 }
    for i, v in ipairs(op) do if v == CONFIG.raidDano then CONFIG.raidDano = op[(i % #op) + 1] return end end
    CONFIG.raidDano = 1
end)
botao(pRaid, 156, "HITBOX: x" .. CONFIG.hitboxEscala, function()
    for i, v in ipairs(ESCALA_PASSOS) do if v == CONFIG.hitboxEscala then CONFIG.hitboxEscala = ESCALA_PASSOS[(i % #ESCALA_PASSOS) + 1] H.restaurarHitbox() return end end
    CONFIG.hitboxEscala = 1.3 H.restaurarHitbox()
end)
switch(pRaid, 194, "Aumentar hitbox", function() return CONFIG.hitbox end, function(v) CONFIG.hitbox = v if not v then H.restaurarHitbox() end end)
switch(pRaid, 232, "Bolas roxas", function() return CONFIG.raidBolas end, function(v) CONFIG.raidBolas = v end)
botao(pRaid, 270, "BATER UMA VEZ (teste)", function() H.status.Text = "teste raid: " .. H.raidBater() .. " alvos" end)
pintarRaid()

local pPvp = paginas["PvP"]
local bPvp = botao(pPvp, 0, "LIGAR PVP", function()
    CONFIG.pvp = not CONFIG.pvp api.pvp(CONFIG.pvp)
    bPvp.Text = CONFIG.pvp and "PVP LIGADO" or "LIGAR PVP"
    bPvp.BackgroundColor3 = CONFIG.pvp and VERDE or CARTAO
end)
botao(pPvp, 42, "DISTANCIA: " .. CONFIG.pvpDist, function()
    local op = { 6, 9, 12, 16, 22 }
    for i, v in ipairs(op) do if v == CONFIG.pvpDist then CONFIG.pvpDist = op[(i % #op) + 1] return end end
    CONFIG.pvpDist = 9
end)
switch(pPvp, 80, "Esquiva lateral", function() return CONFIG.pvpDodge end, function(v) CONFIG.pvpDodge = v end)
switch(pPvp, 118, "Usar skills (1-4)", function() return CONFIG.pvpSkills end, function(v) CONFIG.pvpSkills = v end)
switch(pPvp, 156, "Atravessar paredes", function() return CONFIG.noClip end, function(v) CONFIG.noClip = v end)

local pPlayers = paginas["Players"]
local bAutoPlayers = botao(pPlayers, 0, "LIGAR AUTO FARM PLAYERS", function()
    CONFIG.autoPlayers = not CONFIG.autoPlayers api.players(CONFIG.autoPlayers)
    bAutoPlayers.Text = CONFIG.autoPlayers and "AUTO PLAYERS LIGADO" or "LIGAR AUTO FARM PLAYERS"
    bAutoPlayers.BackgroundColor3 = CONFIG.autoPlayers and VERDE or CARTAO
end)
bDistPlayer = botao(pPlayers, 38, "DISTANCIA: " .. CONFIG.playersDist, function()
    for i, v in ipairs(DIST_PLAYER_PASSOS) do if v == CONFIG.playersDist then CONFIG.playersDist = DIST_PLAYER_PASSOS[(i % #DIST_PLAYER_PASSOS) + 1] bDistPlayer.Text = "DISTANCIA: " .. CONFIG.playersDist return end end
    CONFIG.playersDist = 9 bDistPlayer.Text = "DISTANCIA: 9"
end)
switch(pPlayers, 76, "Travar alvo", function() return CONFIG.playersLock end, function(v) CONFIG.playersLock = v end)
switch(pPlayers, 114, "Invisivel", function() return CONFIG.invis end, function(v) CONFIG.invis = v end)
switch(pPlayers, 152, "Tremor", function() return CONFIG.tremor end, function(v) CONFIG.tremor = v end)

local pExtras = paginas["Extras"]
bFrutasBtn = botao(pExtras, 0, "LIGAR AUTO FRUTAS", function()
    CONFIG.autoFruit = not CONFIG.autoFruit api.fruit(CONFIG.autoFruit)
    bFrutasBtn.Text = CONFIG.autoFruit and ("FRUTAS COLETADAS: " .. H.getFrutas()) or "LIGAR AUTO FRUTAS"
    bFrutasBtn.BackgroundColor3 = CONFIG.autoFruit and VERDE or CARTAO
end)
bEsperaFruta = botao(pExtras, 38, "ESPERA PRA TROCAR: " .. CONFIG.fruitEspera .. "s", function()
    for i, v in ipairs(ESPERA_FRUTA_PASSOS) do if v == CONFIG.fruitEspera then CONFIG.fruitEspera = ESPERA_FRUTA_PASSOS[(i % #ESPERA_FRUTA_PASSOS) + 1] bEsperaFruta.Text = "ESPERA PRA TROCAR: " .. CONFIG.fruitEspera .. "s" return end end
    CONFIG.fruitEspera = 20 bEsperaFruta.Text = "ESPERA PRA TROCAR: 20s"
end)
switch(pExtras, 76, "Trocar servidor sozinho", function() return CONFIG.fruitHop end, function(v) CONFIG.fruitHop = v end)
botao(pExtras, 114, "TROCAR SERVIDOR AGORA", function() H.trocarServidor() end)
botao(pExtras, 152, "ZERAR CONTADOR DE FRUTAS", function() H.zerarFrutas() if bFrutasBtn then bFrutasBtn.Text = "FRUTAS COLETADAS: 0" end end)
switch(pExtras, 190, "Auto farm chest", function() return CONFIG.autoChest end, function(v) CONFIG.autoChest = v api.chest(v) end)
bRaioBtn = botao(pExtras, 228, "RAIO DE BUSCA: MAPA TODO", function()
    for i, v in ipairs(BUSCA_PASSOS) do if v == CONFIG.chestRaio then CONFIG.chestRaio = BUSCA_PASSOS[(i % #BUSCA_PASSOS) + 1] bRaioBtn.Text = "RAIO DE BUSCA: " .. (CONFIG.chestRaio == math.huge and "MAPA TODO" or tostring(CONFIG.chestRaio)) return end end
    CONFIG.chestRaio = math.huge bRaioBtn.Text = "RAIO DE BUSCA: MAPA TODO"
end)
switch(pExtras, 266, "Modo mahoraga", function() return CONFIG.mahoraga end, function(v) CONFIG.mahoraga = v api.mahoraga(v) end)

local pMisc = paginas["Misc"]
switch(pMisc, 0, "Aimbot", function() return CONFIG.aimbot end, function(v) CONFIG.aimbot = v api.aimbot(v) end)
switch(pMisc, 38, "Checar parede", function() return CONFIG.aimParede end, function(v) CONFIG.aimParede = v end)
switch(pMisc, 76, "So segurando botao direito", function() return CONFIG.aimSegurar end, function(v) CONFIG.aimSegurar = v end)

local pAim = paginas["Aim"]
switch(pAim, 0, "TRAVAR ALVO (teleguiado)", function() return CONFIG.aimLock end, function(v) CONFIG.aimLock = v end)
botao(pAim, 38, "Ciclar alvos", function()
    local ordem = { "mobs", "players", "ambos" }
    for i, v in ipairs(ordem) do if v == CONFIG.aimAlvos then CONFIG.aimAlvos = ordem[(i % #ordem) + 1] H.soltarAlvoAim() return end end
    CONFIG.aimAlvos = "mobs" H.soltarAlvoAim()
end)
botao(pAim, 76, "Ciclar FOV", function()
    local passos = { 30, 50, 80, 120, 200, 320 }
    for i, v in ipairs(passos) do if v == CONFIG.aimFov then CONFIG.aimFov = passos[(i % #passos) + 1] H.soltarAlvoAim() return end end
    CONFIG.aimFov = 80 H.soltarAlvoAim()
end)
botao(pAim, 114, "Ciclar parte", function()
    for i, v in ipairs(PARTS) do if v == CONFIG.aimParte then CONFIG.aimParte = PARTS[(i % #PARTS) + 1] return end end
    CONFIG.aimParte = "Head"
end)
botao(pAim, 152, "Ciclar suavidade", function()
    local passos = { 0.08, 0.15, 0.25, 0.35, 0.6, 1 }
    for i, v in ipairs(passos) do if v == CONFIG.aimSuave then CONFIG.aimSuave = passos[(i % #passos) + 1] return end end
    CONFIG.aimSuave = 0.35
end)
botao(pAim, 190, "PREDICAO: " .. CONFIG.aimPredicao, function()
    for i, v in ipairs(PREDICAO_PASSOS) do if v == CONFIG.aimPredicao then CONFIG.aimPredicao = PREDICAO_PASSOS[(i % #PREDICAO_PASSOS) + 1] return end end
    CONFIG.aimPredicao = 0.08
end)
botao(pAim, 228, "Soltar alvo", function() H.soltarAlvoAim() end)

local pParar = paginas["Parar"]
local bParar = botao(pParar, 0, "PARAR TUDO", function() api.pararTudo() end)
bParar.BackgroundColor3 = ALERTA
bParar.TextColor3 = Color3.new(0, 0, 0)
switch(pParar, 44, "Auto farm quest", function() return CONFIG.farm end, function(v) CONFIG.farm = v api.farm(v) end)
switch(pParar, 82, "Auto raid", function() return CONFIG.raid end, function(v) CONFIG.raid = v api.raid(v) pintarRaid() end)
switch(pParar, 120, "PvP", function() return CONFIG.pvp end, function(v) CONFIG.pvp = v api.pvp(v) end)
switch(pParar, 158, "Auto frutas", function() return CONFIG.autoFruit end, function(v) CONFIG.autoFruit = v api.fruit(v) end)
switch(pParar, 196, "Auto farm players", function() return CONFIG.autoPlayers end, function(v) CONFIG.autoPlayers = v api.players(v) end)
switch(pParar, 234, "Modo mahoraga", function() return CONFIG.mahoraga end, function(v) CONFIG.mahoraga = v api.mahoraga(v) end)
switch(pParar, 272, "Mega fast attack", function() return CONFIG.megaFast end, function(v) CONFIG.megaFast = v api.mega(v) end)

player.Chatted:Connect(function(msg)
    local m = msg:lower():gsub("%s+", "")
    if m == "/farm" then CONFIG.farm = not CONFIG.farm api.farm(CONFIG.farm) janela.Visible = true
    elseif m == "/raid" then CONFIG.raid = not CONFIG.raid api.raid(CONFIG.raid) pintarRaid() janela.Visible = true
    elseif m == "/pvp" then CONFIG.pvp = not CONFIG.pvp api.pvp(CONFIG.pvp) janela.Visible = true
    elseif m == "/players" then CONFIG.autoPlayers = not CONFIG.autoPlayers api.players(CONFIG.autoPlayers) janela.Visible = true
    elseif m == "/fruta" or m == "/frutas" then CONFIG.autoFruit = not CONFIG.autoFruit api.fruit(CONFIG.autoFruit) janela.Visible = true
    elseif m == "/hop" then H.trocarServidor()
    elseif m == "/mega" then CONFIG.megaFast = not CONFIG.megaFast api.mega(CONFIG.megaFast) janela.Visible = true
    elseif m == "/soltar" then H.removerBring()
    elseif m == "/parar" then api.pararTudo()
    elseif m == "/menu" or m == "/67" then janela.Visible = not janela.Visible
    end
end)

UIS.InputBegan:Connect(function(i, gp)
    if gp then return end
    if i.KeyCode == Enum.KeyCode.RightShift then janela.Visible = not janela.Visible end
end)

GENV.Hub67PintarRaid = pintarRaid
GENV.Hub67DestroyUI = function() pcall(function() gui:Destroy() end) end

task.spawn(function()
    while gui and gui.Parent do
        if status and H.status then status.Text = H.status.Text end
        if bFrutasBtn and CONFIG.autoFruit then bFrutasBtn.Text = "FRUTAS COLETADAS: " .. H.getFrutas() end
        task.wait(0.2)
    end
end)

-- ====== PREENCHE AQUI DEPOIS ======
local MEU_CANAL = ""
local MEU_DISCORD = ""
-- =================================

local textoNome = "67 HUB by kakauzinexploits"
if MEU_CANAL ~= "" then textoNome = textoNome .. "\nCanal: " .. MEU_CANAL end
if MEU_DISCORD ~= "" then textoNome = textoNome .. "\nDiscord: " .. MEU_DISCORD end

local nomeGrudado = make("TextLabel", {
    Size = UDim2.fromOffset(340, 52),
    Position = UDim2.new(0, 8, 1, -60),
    BackgroundTransparency = 1,
    Text = textoNome,
    TextColor3 = WHITE,
    TextTransparency = 0.15,
    Font = Enum.Font.GothamBlack,
    TextSize = 13,
    TextXAlignment = Enum.TextXAlignment.Left,
    TextYAlignment = Enum.TextYAlignment.Bottom,
    ZIndex = 9999,
}, gui)
make("UIStroke", { Color = Color3.new(0,0,0), Thickness = 1, Transparency = 0.4 }, nomeGrudado)

print("[67] UI carregada")