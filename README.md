-- DDS_chatbot | Anti-Ragdoll v2 (анти-рагдолл + анти-откид)
local P = game:GetService("Players")
local RS = game:GetService("RunService")
local LP = P.LocalPlayer

-- ===== НАСТРОЙКИ =====
local DEBUG = false  -- true: пишет в консоль (F9), что появляется/меняется в персонаже при ударе
local MAX_UP = 60    -- максимум скорости вверх (выше срезается); подбери под игру

local guiParent = (gethui and gethui()) or game:GetService("CoreGui")
if guiParent:FindFirstChild("DDS_AR") then guiParent.DDS_AR:Destroy() end

-- ===== UI =====
local SG = Instance.new("ScreenGui")
SG.Name = "DDS_AR"
SG.Parent = guiParent
SG.ResetOnSpawn = false
SG.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local F = Instance.new("Frame")
F.Size = UDim2.new(0, 220, 0, 175)
F.Position = UDim2.new(0, 20, 0, 20)
F.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
F.BorderSizePixel = 0
F.Active = true
F.Draggable = true
F.Parent = SG
Instance.new("UICorner", F).CornerRadius = UDim.new(0, 12)
local s = Instance.new("UIStroke", F)
s.Color = Color3.fromRGB(0, 255, 150)
s.Thickness = 1.5

local T = Instance.new("TextLabel")
T.Size = UDim2.new(1, -40, 0, 28)
T.Text = "Anti-Ragdoll v2"
T.TextColor3 = Color3.fromRGB(0, 255, 150)
T.BackgroundTransparency = 1
T.Font = Enum.Font.GothamBold
T.TextSize = 14
T.Parent = F

local CB = Instance.new("TextButton")
CB.Size = UDim2.new(0, 24, 0, 24)
CB.Position = UDim2.new(1, -30, 0, 2)
CB.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
CB.TextColor3 = Color3.fromRGB(255, 80, 80)
CB.Text = "X"
CB.Font = Enum.Font.GothamBold
CB.TextSize = 14
CB.BorderSizePixel = 0
CB.Parent = F
Instance.new("UICorner", CB).CornerRadius = UDim.new(1, 0)

local MainBtn = Instance.new("TextButton")
MainBtn.Size = UDim2.new(1, -20, 0, 50)
MainBtn.Position = UDim2.new(0, 10, 0, 38)
MainBtn.BackgroundColor3 = Color3.fromRGB(120, 40, 40)
MainBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
MainBtn.Text = "АНТИ-РАГДОЛЛ: ВЫКЛ"
MainBtn.Font = Enum.Font.GothamBold
MainBtn.TextSize = 14
MainBtn.BorderSizePixel = 0
MainBtn.Parent = F
Instance.new("UICorner", MainBtn).CornerRadius = UDim.new(0, 8)

local KnockBtn = Instance.new("TextButton")
KnockBtn.Size = UDim2.new(1, -20, 0, 30)
KnockBtn.Position = UDim2.new(0, 10, 0, 96)
KnockBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 90)
KnockBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
KnockBtn.Text = "Анти-откид: ВЫКЛ"
KnockBtn.Font = Enum.Font.GothamBold
KnockBtn.TextSize = 11
KnockBtn.BorderSizePixel = 0
KnockBtn.Parent = F
Instance.new("UICorner", KnockBtn).CornerRadius = UDim.new(0, 8)

local Stat = Instance.new("TextLabel")
Stat.Size = UDim2.new(1, -20, 0, 30)
Stat.Position = UDim2.new(0, 10, 0, 132)
Stat.Text = "Статус: выкл"
Stat.TextColor3 = Color3.fromRGB(180, 180, 200)
Stat.BackgroundTransparency = 1
Stat.Font = Enum.Font.Gotham
Stat.TextSize = 10
Stat.TextWrapped = true
Stat.TextYAlignment = Enum.TextYAlignment.Top
Stat.Parent = F

local MB = Instance.new("TextButton")
MB.Size = UDim2.new(0, 50, 0, 50)
MB.Position = UDim2.new(0, 20, 0, 20)
MB.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
MB.TextColor3 = Color3.fromRGB(0, 255, 150)
MB.Text = "AR"
MB.Font = Enum.Font.GothamBold
MB.TextSize = 15
MB.BorderSizePixel = 0
MB.Visible = false
MB.Active = true
MB.Draggable = true
MB.Parent = SG
Instance.new("UICorner", MB).CornerRadius = UDim.new(1, 0)
local mS = Instance.new("UIStroke", MB)
mS.Color = Color3.fromRGB(0, 255, 150)
mS.Thickness = 2

-- ===== ЛОГИКА =====
local antiRagdoll = false
local noKnock = false
local lastWS = 16
local lastJointFix = 0
local charConns = {}

local BAD_STATES = {
    Enum.HumanoidStateType.Ragdoll,
    Enum.HumanoidStateType.FallingDown,
    Enum.HumanoidStateType.PlatformStanding,
    Enum.HumanoidStateType.Physics,
}

-- Объекты, которыми обычно толкают персонажа
local FORCE_CLASSES = {
    BodyVelocity = true, BodyForce = true, BodyThrust = true,
    BodyPosition = true, BodyAngularVelocity = true,
    VectorForce = true, LinearVelocity = true,
}

local function getParts()
    local char = LP.Character
    if not char then return end
    return char, char:FindFirstChildOfClass("Humanoid"), char:FindFirstChild("HumanoidRootPart")
end

local function setStatesEnabled(hum, value)
    for _, st in ipairs(BAD_STATES) do
        pcall(function() hum:SetStateEnabled(st, value) end)
    end
end

local function refreshStatus()
    if antiRagdoll and noKnock then
        Stat.Text = "Не уронят и не откинут"
    elseif antiRagdoll then
        Stat.Text = "Не уронят"
    elseif noKnock then
        Stat.Text = "Не откинут"
    else
        Stat.Text = "Статус: выкл"
    end
end

-- Слушаем персонажа: новые силы (откид) убираем сразу, не ждём кадра
local function bindChar(char)
    for _, c in ipairs(charConns) do c:Disconnect() end
    charConns = {}
    if not char then return end

    table.insert(charConns, char.DescendantAdded:Connect(function(d)
        if DEBUG then print("[DDS] +", d.ClassName, d:GetFullName()) end
        if noKnock and FORCE_CLASSES[d.ClassName] and not d:FindFirstAncestorOfClass("Tool") then
            task.defer(function() pcall(function() d:Destroy() end) end)
        end
    end))

    if DEBUG then
        table.insert(charConns, char.AttributeChanged:Connect(function(a)
            print("[DDS] attr char", a, char:GetAttribute(a))
        end))
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            table.insert(charConns, hum.StateChanged:Connect(function(o, n)
                print("[DDS] state", o, "->", n)
            end))
            table.insert(charConns, hum.AttributeChanged:Connect(function(a)
                print("[DDS] attr hum", a, hum:GetAttribute(a))
            end))
        end
    end
end

-- Анти-рагдолл (после физики)
RS.Heartbeat:Connect(function()
    if not antiRagdoll then return end
    local char, hum, hrp = getParts()
    if not hum then return end

    setStatesEnabled(hum, false)
    if hum.PlatformStand then hum.PlatformStand = false end
    if hum.Sit then hum.Sit = false end

    local st = hum:GetState()
    if st == Enum.HumanoidStateType.Ragdoll
    or st == Enum.HumanoidStateType.FallingDown
    or st == Enum.HumanoidStateType.PlatformStanding
    or st == Enum.HumanoidStateType.Physics then
        hum:ChangeState(Enum.HumanoidStateType.Running)
    end

    -- Скорость/поворот, если игра их обнуляет на время рагдолла
    if hum.WalkSpeed > 0 then lastWS = hum.WalkSpeed else hum.WalkSpeed = lastWS end
    if not hum.AutoRotate then hum.AutoRotate = true end

    -- Суставы: рагдолл через BallSocket/Motor6D (раз в 0.1с, чтобы не грузить)
    if os.clock() - lastJointFix > 0.1 then
        lastJointFix = os.clock()
        for _, d in ipairs(char:GetDescendants()) do
            if d:IsA("BallSocketConstraint") then
                if d.Enabled then d.Enabled = false end
            elseif d:IsA("Motor6D") then
                if not d.Enabled then d.Enabled = true end
            end
        end
    end

    -- Если всё же завалило набок — ставим обратно на ноги
    if hrp and hrp.CFrame.UpVector.Y < 0.5 then
        local look = hrp.CFrame.LookVector
        local flat = Vector3.new(look.X, 0, look.Z)
        if flat.Magnitude < 0.05 then flat = Vector3.new(0, 0, -1) end
        hrp.CFrame = CFrame.lookAt(hrp.Position, hrp.Position + flat.Unit)
    end
end)

-- Анти-откид (до физики, чтобы импульс не успел отработать)
RS.PreSimulation:Connect(function()
    if not noKnock then return end
    local char, hum, hrp = getParts()
    if not (hum and hrp) then return end

    -- убрать силы, что уже висят на персонаже
    for _, d in ipairs(char:GetDescendants()) do
        if FORCE_CLASSES[d.ClassName] and not d:FindFirstAncestorOfClass("Tool") then
            pcall(function() d:Destroy() end)
        end
    end

    hrp.AssemblyAngularVelocity = Vector3.zero

    local vel = hrp.AssemblyLinearVelocity
    local md = hum.MoveDirection
    local flat = Vector3.new(md.X, 0, md.Z)
    local hx, hz = 0, 0
    if flat.Magnitude > 0.01 then
        local fwd = flat.Unit
        local own = math.clamp(vel:Dot(fwd), 0, math.max(hum.WalkSpeed, 1) * 1.1)
        hx, hz = fwd.X * own, fwd.Z * own
    end
    hrp.AssemblyLinearVelocity = Vector3.new(hx, math.min(vel.Y, MAX_UP), hz)
end)

MainBtn.MouseButton1Click:Connect(function()
    antiRagdoll = not antiRagdoll
    if antiRagdoll then
        MainBtn.Text = "АНТИ-РАГДОЛЛ: ВКЛ"
        MainBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 120)
    else
        MainBtn.Text = "АНТИ-РАГДОЛЛ: ВЫКЛ"
        MainBtn.BackgroundColor3 = Color3.fromRGB(120, 40, 40)
        local _, hum = getParts()
        if hum then setStatesEnabled(hum, true) end
    end
    refreshStatus()
end)

KnockBtn.MouseButton1Click:Connect(function()
    noKnock = not noKnock
    if noKnock then
        KnockBtn.Text = "Анти-откид: ВКЛ"
        KnockBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 120)
    else
        KnockBtn.Text = "Анти-откид: ВЫКЛ"
        KnockBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 90)
    end
    refreshStatus()
end)

CB.MouseButton1Click:Connect(function()
    F.Visible = false
    MB.Visible = true
end)
MB.MouseButton1Click:Connect(function()
    F.Visible = true
    MB.Visible = false
end)

LP.CharacterAdded:Connect(function(char)
    bindChar(char)
end)
bindChar(LP.Character)

print("[DDS] Anti-Ragdoll v2 loaded")
