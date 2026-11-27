-- WESTY V6 | BIG MASTER ESP EDITION
-- Smooth Combat Scrolling Update + Aimbot
-- LocalScript
-- StarterPlayer > StarterPlayerScripts

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local SoundService = game:GetService("SoundService")

local player = Players.LocalPlayer
local pg = player:WaitForChild("PlayerGui")

if pg:FindFirstChild("Westy") then
    pg.Westy:Destroy()
end

local oldSound = SoundService:FindFirstChild("WestyTap")
if oldSound then oldSound:Destroy() end

local tapSound = Instance.new("Sound")
tapSound.Name = "WestyTap"
tapSound.SoundId = "rbxassetid://15675059323"
tapSound.Volume = 0.4
tapSound.Parent = SoundService

local function playClick()
    tapSound:Stop()
    tapSound.TimePosition = 0
    tapSound:Play()
end

local C = {
    bg = Color3.fromRGB(13,13,17),
    panel = Color3.fromRGB(19,19,24),
    inner = Color3.fromRGB(29,29,35),
    border = Color3.fromRGB(43,43,51),
    white = Color3.fromRGB(235,235,240),
    gray = Color3.fromRGB(115,115,125),
    green = Color3.fromRGB(40,210,100),
    off = Color3.fromRGB(65,65,75),
    red = Color3.fromRGB(255,55,55)
}

local function make(class,parent,props)
    local obj = Instance.new(class)
    for k,v in pairs(props) do
        obj[k] = v
    end
    obj.Parent = parent
    return obj
end

local function round(obj,n)
    make("UICorner",obj,{
        CornerRadius = UDim.new(0,n)
    })
end

local function label(parent,str,pos,size,font,color,bold)
    return make("TextLabel",parent,{
        BackgroundTransparency = 1,
        Text = str,
        Position = pos,
        Size = size,
        Font = bold and Enum.Font.GothamBold or Enum.Font.Gotham,
        TextSize = font,
        TextColor3 = color or C.white,
        TextXAlignment = Enum.TextXAlignment.Left
    })
end

local updateESP

-- GUI

local gui = make("ScreenGui",pg,{
    Name = "Westy",
    ResetOnSpawn = false,
    IgnoreGuiInset = true
})

local main = make("Frame",gui,{
    Name = "Main",
    Size = UDim2.fromOffset(620,460),
    Position = UDim2.fromScale(0.5,0.5),
    AnchorPoint = Vector2.new(0.5,0.5),
    BackgroundColor3 = C.bg,
    BorderSizePixel = 0
})
round(main,17)

make("UIStroke",main,{
    Color = C.border,
    Thickness = 1
})

local scale = make("UIScale",main,{Scale = 1})
local camera = workspace.CurrentCamera

local function updateScale()
    if camera then
        local v = camera.ViewportSize
        scale.Scale = math.min(1,v.X/640,v.Y/480)
    end
end

updateScale()

if camera then
    camera:GetPropertyChangedSignal("ViewportSize"):Connect(updateScale)
end

-- WINDOW DRAG

local drag = make("Frame",main,{
    Size = UDim2.new(1,0,0,47),
    BackgroundTransparency = 1
})

local dragging = false
local dragStart
local startPosition

drag.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPosition = main.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local d = input.Position - dragStart

        main.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset+d.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset+d.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

-- SEARCH

local search = make("Frame",main,{
    Position = UDim2.fromOffset(12,10),
    Size = UDim2.fromOffset(145,28),
    BackgroundColor3 = C.panel
})
round(search,8)

label(search,"Search...",UDim2.fromOffset(9,0),
    UDim2.new(1,-10,1,0),11,C.gray)

-- TITLE / THEMES

local title = label(main,"WESTY",
    UDim2.new(0.35,0,0,0),
    UDim2.new(0.3,0,0,45),19,C.white,true)

title.TextXAlignment = Enum.TextXAlignment.Center
title.Active = true

local themes = {
    Color3.fromRGB(13,13,17),
    Color3.fromRGB(15,24,43),
    Color3.fromRGB(35,17,40),
    Color3.fromRGB(15,35,29),
    Color3.fromRGB(42,25,15),
    Color3.fromRGB(35,20,20)
}

local themeIndex = 1

title.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        playClick()
        themeIndex = themeIndex % #themes + 1
        main.BackgroundColor3 = themes[themeIndex]
    end
end)

-- CLOSE / FLOATING LOGO

local close = make("TextButton",main,{
    Position = UDim2.new(1,-44,0,7),
    Size = UDim2.fromOffset(35,35),
    BackgroundColor3 = Color3.fromRGB(40,40,47),
    Text = "×",
    TextColor3 = C.white,
    TextSize = 29,
    Font = Enum.Font.GothamBold
})
round(close,9)

local logo = make("TextButton",gui,{
    Name = "FloatingW",
    Size = UDim2.fromOffset(54,54),
    Position = UDim2.new(0,20,0.5,-27),
    BackgroundColor3 = C.panel,
    Text = "W",
    TextColor3 = C.white,
    TextSize = 26,
    Font = Enum.Font.GothamBlack,
    Visible = false,
    AutoButtonColor = false
})
round(logo,100)

make("UIStroke",logo,{
    Color = C.border,
    Thickness = 2
})

close.MouseButton1Click:Connect(function()
    playClick()
    main.Visible = false
    logo.Visible = true
end)

local logoDragging = false
local logoStart
local logoPosition
local logoMoved = false

logo.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        logoDragging = true
        logoMoved = false
        logoStart = input.Position
        logoPosition = logo.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if logoDragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local d = input.Position - logoStart

        if d.Magnitude > 6 then
            logoMoved = true
        end

        if logoMoved then
            logo.Position = UDim2.new(
                logoPosition.X.Scale,
                logoPosition.X.Offset+d.X,
                logoPosition.Y.Scale,
                logoPosition.Y.Offset+d.Y
            )
        end
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        if logoDragging and not logoMoved then
            playClick()
            main.Visible = true
            logo.Visible = false
        end
        logoDragging = false
    end
end)

-- NAVIGATION

local nav = make("Frame",main,{
    Position = UDim2.fromOffset(12,48),
    Size = UDim2.new(1,-24,0,39),
    BackgroundColor3 = C.panel
})
round(nav,9)

local names = {"Home","Combat","Visual","Misc","Config"}
local pages = {}
local tabs = {}

for i,name in ipairs(names) do
    local tab = make("TextButton",nav,{
        Position = UDim2.new((i-1)*0.2,3,0,3),
        Size = UDim2.new(0.2,-6,1,-6),
        BackgroundColor3 = C.panel,
        Text = name,
        TextColor3 = C.gray,
        TextSize = 12,
        Font = Enum.Font.Gotham,
        AutoButtonColor = false
    })

    round(tab,7)
    tabs[name] = tab
end

local function newPage(name)
    local p = make("Frame",main,{
        Name = name,
        Position = UDim2.fromOffset(12,96),
        Size = UDim2.new(1,-24,1,-108),
        BackgroundTransparency = 1,
        Visible = false
    })

    pages[name] = p
    return p
end

local home = newPage("Home")
local combat = newPage("Combat")
local visual = newPage("Visual")
local misc = newPage("Misc")
local config = newPage("Config")

local function switchPage(name)
    for n,p in pairs(pages) do
        p.Visible = n == name
    end

    for n,t in pairs(tabs) do
        t.BackgroundColor3 = n == name and C.inner or C.panel
        t.TextColor3 = n == name and C.white or C.gray
    end
end

for name,tab in pairs(tabs) do
    tab.MouseButton1Click:Connect(function()
        playClick()
        switchPage(name)
    end)
end

-- HOME

local welcome = label(home,"WELCOME TO WESTY",
    UDim2.new(0,0,0,110),
    UDim2.new(1,0,0,40),23,C.white,true)

welcome.TextXAlignment = Enum.TextXAlignment.Center

local sub = label(home,"Choose a page to get started.",
    UDim2.new(0,0,0,150),
    UDim2.new(1,0,0,30),12,C.gray)

sub.TextXAlignment = Enum.TextXAlignment.Center

-- PANELS

local function panel(parent,name,x,height)
    local p = make("Frame",parent,{
        Position = UDim2.fromOffset(x,0),
        Size = UDim2.fromOffset(294,height or 460),
        BackgroundColor3 = C.panel
    })

    round(p,12)

    make("UIStroke",p,{
        Color = C.border,
        Thickness = 1
    })

    label(p,name,UDim2.fromOffset(12,5),
        UDim2.new(1,-24,0,25),13,C.white,true)

    make("Frame",p,{
        Position = UDim2.fromOffset(12,31),
        Size = UDim2.new(1,-24,0,1),
        BackgroundColor3 = C.border,
        BorderSizePixel = 0
    })

    return p
end

-- SMOOTH COMBAT SCROLL

local combatScroll = make("ScrollingFrame",combat,{
    Name = "CombatScroll",
    Position = UDim2.fromOffset(0,0),
    Size = UDim2.new(1,0,1,0),
    BackgroundTransparency = 1,
    BorderSizePixel = 0,

    ScrollBarThickness = 4,
    ScrollBarImageColor3 = C.green,
    ScrollBarImageTransparency = 0.1,

    ScrollingDirection = Enum.ScrollingDirection.Y,
    AutomaticCanvasSize = Enum.AutomaticSize.None,
    CanvasSize = UDim2.fromOffset(0,490),

    ElasticBehavior = Enum.ElasticBehavior.WhenScrollable,
    ScrollingEnabled = true
})

combatScroll.VerticalScrollBarInset = Enum.ScrollBarInset.ScrollBar

local combatPanel = panel(combatScroll,"Combat Features",0,460)
local visualPanel = panel(combatScroll,"Visual Features",302,460)

combatScroll.CanvasSize = UDim2.fromOffset(0,490)

-- STATES

local states = {
    ["ESP Players"] = true,
    ["Name ESP"] = true,
    ["Distance ESP"] = true,
    ["Box ESP"] = false,
    ["Highlight"] = true,
    ["Show Team"] = false
}

-- ESP MASTER BUTTON

local masterButton = make("TextButton",visualPanel,{
    Name = "MasterESP",
    Position = UDim2.fromOffset(12,42),
    Size = UDim2.new(1,-24,0,54),
    BackgroundColor3 = C.off,
    Text = "",
    AutoButtonColor = false
})

round(masterButton,12)

make("UIStroke",masterButton,{
    Color = C.border,
    Thickness = 1.5
})

local masterTitle = label(masterButton,"ESP PLAYERS",
    UDim2.fromOffset(13,4),
    UDim2.new(1,-65,0,25),16,C.white,true)

local masterSubtitle = label(masterButton,"MASTER SWITCH  •  OFF",
    UDim2.fromOffset(13,29),
    UDim2.new(1,-65,0,17),9,C.gray,true)

local masterDot = make("Frame",masterButton,{
    AnchorPoint = Vector2.new(1,0.5),
    Position = UDim2.new(1,-13,0.5,0),
    Size = UDim2.fromOffset(23,23),
    BackgroundColor3 = C.white
})

round(masterDot,20)

-- INDIVIDUAL ESP BUTTONS

local function makeSmallToggle(name,y)
    local row = make("Frame",visualPanel,{
        Position = UDim2.fromOffset(12,y),
        Size = UDim2.new(1,-24,0,37),
        BackgroundColor3 = C.inner
    })

    round(row,8)

    label(row,name,UDim2.fromOffset(10,0),
        UDim2.new(0.65,0,1,0),11,C.white,true)

    local button = make("TextButton",row,{
        Position = UDim2.new(1,-52,0,7),
        Size = UDim2.fromOffset(42,23),
        BackgroundColor3 = C.off,
        Text = "",
        AutoButtonColor = false
    })

    round(button,15)

    local dot = make("Frame",button,{
        Position = UDim2.fromOffset(3,3),
        Size = UDim2.fromOffset(17,17),
        BackgroundColor3 = C.white
    })

    round(dot,15)

    local function refresh()
        local on = states[name]

        button.BackgroundColor3 = on and C.green or C.off

        dot.Position = on
            and UDim2.new(1,-20,0,3)
            or UDim2.fromOffset(3,3)
    end

    button.MouseButton1Click:Connect(function()
        playClick()
        states[name] = not states[name]
        refresh()
        updateESP()
    end)

    refresh()
end

makeSmallToggle("Name ESP",105)
makeSmallToggle("Distance ESP",147)
makeSmallToggle("Box ESP",189)
makeSmallToggle("Highlight",231)
makeSmallToggle("Show Team",273)

-- MASTER SWITCH

local function refreshMaster()
    local on = states["ESP Players"]

    masterButton.BackgroundColor3 = on
        and Color3.fromRGB(20,95,53)
        or C.off

    masterDot.BackgroundColor3 = on and C.green or C.white

    masterSubtitle.Text = on
        and "MASTER SWITCH  •  ON"
        or "MASTER SWITCH  •  OFF"
end

masterButton.MouseButton1Click:Connect(function()
    playClick()
    states["ESP Players"] = not states["ESP Players"]
    refreshMaster()
    updateESP()
end)

-- COMBAT SIDE

local combatStates = {}
local onToggle = {}   -- optional callbacks per toggle name

-- true if nothing solid is between your camera and the part
-- (ignores glass / transparent / non-collidable parts)
local function isVisible(part, character)
    local cam = workspace.CurrentCamera
    local origin = cam.CFrame.Position
    local dir = part.Position - origin

    local ignore = {player.Character, character}
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude

    for _ = 1, 10 do
        params.FilterDescendantsInstances = ignore
        local hit = workspace:Raycast(origin, dir, params)

        if not hit then return true end

        local inst = hit.Instance
        if inst:IsA("Terrain") then return false end

        if inst.Transparency >= 0.9 or not inst.CanCollide then
            table.insert(ignore, inst)
        else
            return false
        end
    end

    return false
end

local function addBasicToggle(parent,name,y)
    local row = make("Frame",parent,{
        Position = UDim2.fromOffset(10,y),
        Size = UDim2.new(1,-20,0,34),
        BackgroundTransparency = 1
    })

    label(row,name,UDim2.fromOffset(3,0),
        UDim2.new(0.7,0,1,0),12,C.white)

    local button = make("TextButton",row,{
        Position = UDim2.new(1,-53,0,5),
        Size = UDim2.fromOffset(44,23),
        BackgroundColor3 = C.off,
        Text = "",
        AutoButtonColor = false
    })

    round(button,15)

    local dot = make("Frame",button,{
        Position = UDim2.fromOffset(3,3),
        Size = UDim2.fromOffset(17,17),
        BackgroundColor3 = C.white
    })

    round(dot,15)

    local on = false

    button.MouseButton1Click:Connect(function()
        playClick()
        on = not on
        combatStates[name] = on

        if onToggle[name] then
            onToggle[name](on)
        end

        button.BackgroundColor3 = on and C.green or C.off

        dot.Position = on
            and UDim2.new(1,-20,0,3)
            or UDim2.fromOffset(3,3)
    end)
end

local combatFeatures = {
    "Aimbot",
    "Wall Check",
    "Team Check",
    "Teleport",
    "Knockback"
}

for i,name in ipairs(combatFeatures) do
    addBasicToggle(combatPanel,name,40+(i-1)*45)
end

-- TELEPORT MENU (opens when the Teleport toggle is on)

local tpPanel = make("Frame",gui,{
    Name = "TeleportMenu",
    AnchorPoint = Vector2.new(1,0.5),
    Position = UDim2.new(1,-20,0.5,0),
    Size = UDim2.fromOffset(230,290),
    BackgroundColor3 = C.bg,
    BorderSizePixel = 0,
    Visible = false
})
round(tpPanel,14)

make("UIStroke",tpPanel,{
    Color = C.border,
    Thickness = 1
})

local tpTitle = label(tpPanel,"TELEPORT",
    UDim2.fromOffset(14,0),
    UDim2.new(1,-28,0,38),14,C.white,true)

tpTitle.Active = true

local tpDragging = false
local tpDragStart
local tpStartPos

tpTitle.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        tpDragging = true
        tpDragStart = input.Position
        tpStartPos = tpPanel.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if tpDragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local d = input.Position - tpDragStart

        tpPanel.Position = UDim2.new(
            tpStartPos.X.Scale,
            tpStartPos.X.Offset+d.X,
            tpStartPos.Y.Scale,
            tpStartPos.Y.Offset+d.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        tpDragging = false
    end
end)

local tpList = make("ScrollingFrame",tpPanel,{
    Position = UDim2.fromOffset(10,42),
    Size = UDim2.new(1,-20,1,-52),
    BackgroundTransparency = 1,
    BorderSizePixel = 0,
    ScrollBarThickness = 3,
    ScrollBarImageColor3 = C.green,
    CanvasSize = UDim2.new(0,0,0,0),
    AutomaticCanvasSize = Enum.AutomaticSize.Y
})

make("UIListLayout",tpList,{
    Padding = UDim.new(0,6),
    SortOrder = Enum.SortOrder.Name
})

local function teleportTo(target)
    local myChar = player.Character
    local targetChar = target.Character

    local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
    local targetRoot = targetChar and targetChar:FindFirstChild("HumanoidRootPart")

    if myRoot and targetRoot then
        myChar:PivotTo(targetRoot.CFrame * CFrame.new(0,0,4))
    end
end

local function refreshTeleportList()
    for _,child in ipairs(tpList:GetChildren()) do
        if not child:IsA("UIListLayout") then
            child:Destroy()
        end
    end

    local count = 0

    for _,p in ipairs(Players:GetPlayers()) do
        if p ~= player then
            count += 1

            local row = make("Frame",tpList,{
                Name = p.Name,
                Size = UDim2.new(1,-6,0,38),
                BackgroundColor3 = C.inner
            })
            round(row,8)

            local nameText = label(row,p.DisplayName,
                UDim2.fromOffset(10,0),
                UDim2.new(1,-84,1,0),12,C.white,true)
            nameText.TextTruncate = Enum.TextTruncate.AtEnd

            local selectBtn = make("TextButton",row,{
                AnchorPoint = Vector2.new(1,0.5),
                Position = UDim2.new(1,-6,0.5,0),
                Size = UDim2.fromOffset(62,26),
                BackgroundColor3 = C.green,
                Text = "Select",
                TextColor3 = C.white,
                TextSize = 12,
                Font = Enum.Font.GothamBold
            })
            round(selectBtn,7)

            selectBtn.MouseButton1Click:Connect(function()
                playClick()
                teleportTo(p)
            end)
        end
    end

    if count == 0 then
        local empty = label(tpList,"No other players",
            UDim2.fromOffset(0,0),
            UDim2.new(1,0,0,30),12,C.gray)
        empty.Name = "Empty"
    end
end

Players.PlayerAdded:Connect(refreshTeleportList)

Players.PlayerRemoving:Connect(function()
    task.defer(refreshTeleportList)
end)

onToggle["Teleport"] = function(on)
    tpPanel.Visible = on

    if on then
        refreshTeleportList()
    end
end

-- KNOCKBACK TOGGLE (needs Knockback_Server.lua in ServerScriptService)

onToggle["Knockback"] = function(on)
    local remote = game:GetService("ReplicatedStorage"):FindFirstChild("KnockbackShield")

    if remote then
        remote:FireServer(on)
    else
        warn("Knockback: server script not found")
    end
end

-- MISC PAGE: CROSSHAIR

local crosshair = make("Frame",gui,{
    Name = "Crosshair",
    AnchorPoint = Vector2.new(0.5,0.5),
    Position = UDim2.fromScale(0.5,0.5),
    Size = UDim2.fromOffset(0,0),
    BackgroundTransparency = 1,
    ZIndex = 50,
    Visible = false
})

local function crossLine(anchor,pos,size)
    make("Frame",crosshair,{
        AnchorPoint = anchor,
        Position = pos,
        Size = size,
        BackgroundColor3 = C.green,
        BorderSizePixel = 0,
        ZIndex = 50
    })
end

crossLine(Vector2.new(1,0.5), UDim2.fromOffset(-4,0), UDim2.fromOffset(10,2))  -- left
crossLine(Vector2.new(0,0.5), UDim2.fromOffset(4,0),  UDim2.fromOffset(10,2))  -- right
crossLine(Vector2.new(0.5,1), UDim2.fromOffset(0,-4), UDim2.fromOffset(2,10))  -- up
crossLine(Vector2.new(0.5,0), UDim2.fromOffset(0,4),  UDim2.fromOffset(2,10))  -- down

onToggle["Crosshair"] = function(on)
    crosshair.Visible = on
end

local miscPanel = panel(misc,"Misc Features",0,352)
addBasicToggle(miscPanel,"Crosshair",40)

-- ESP OBJECTS

local espObjects = {}
local characterConnections = {}

local function removeESP(target)
    local data = espObjects[target]

    if data then
        data.billboard:Destroy()
        data.highlight:Destroy()
        espObjects[target] = nil
    end
end

local function createESP(target)
    if target == player or espObjects[target] then
        return
    end

    local billboard = Instance.new("BillboardGui")
    billboard.Name = "WestyESP"
    billboard.Size = UDim2.fromOffset(140,135)
    billboard.StudsOffset = Vector3.new(0,2.8,0)
    billboard.AlwaysOnTop = true
    billboard.MaxDistance = math.huge
    billboard.LightInfluence = 0
    billboard.Enabled = false
    billboard.Parent = pg

    local nameLabel = Instance.new("TextLabel")
    nameLabel.Name = "PlayerName"
    nameLabel.BackgroundTransparency = 1
    nameLabel.Size = UDim2.new(1,0,0,18)
    nameLabel.Position = UDim2.fromOffset(0,0)
    nameLabel.Font = Enum.Font.GothamBold
    nameLabel.TextSize = 13
    nameLabel.TextColor3 = C.white
    nameLabel.TextStrokeTransparency = 0.2
    nameLabel.Visible = false
    nameLabel.Parent = billboard

    local teamLabel = Instance.new("TextLabel")
    teamLabel.Name = "Team"
    teamLabel.BackgroundTransparency = 1
    teamLabel.Size = UDim2.new(1,0,0,16)
    teamLabel.Position = UDim2.fromOffset(0,18)
    teamLabel.Font = Enum.Font.Gotham
    teamLabel.TextSize = 10
    teamLabel.TextColor3 = C.green
    teamLabel.TextStrokeTransparency = 0.2
    teamLabel.Visible = false
    teamLabel.Parent = billboard

    local distanceLabel = Instance.new("TextLabel")
    distanceLabel.Name = "Distance"
    distanceLabel.BackgroundTransparency = 1
    distanceLabel.Size = UDim2.new(1,0,0,16)
    distanceLabel.Position = UDim2.fromOffset(0,116)
    distanceLabel.Font = Enum.Font.GothamBold
    distanceLabel.TextSize = 11
    distanceLabel.TextColor3 = C.green
    distanceLabel.TextStrokeTransparency = 0.2
    distanceLabel.Visible = false
    distanceLabel.Parent = billboard

    local box = Instance.new("Frame")
    box.Name = "Box"
    box.AnchorPoint = Vector2.new(0.5,0.5)
    box.Position = UDim2.fromScale(0.5,0.53)
    box.Size = UDim2.fromOffset(46,76)
    box.BackgroundTransparency = 1
    box.Visible = false
    box.Parent = billboard

    local stroke = Instance.new("UIStroke")
    stroke.Color = C.green
    stroke.Thickness = 1.5
    stroke.Parent = box

    local highlight = Instance.new("Highlight")
    highlight.Name = "WestyHighlight"
    highlight.FillColor = C.green
    highlight.OutlineColor = C.green
    highlight.FillTransparency = 0.5
    highlight.OutlineTransparency = 0
    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    highlight.Enabled = false

    espObjects[target] = {
        billboard = billboard,
        nameLabel = nameLabel,
        teamLabel = teamLabel,
        distanceLabel = distanceLabel,
        box = box,
        highlight = highlight
    }

    local function attachCharacter(character)
        local root = character:WaitForChild("HumanoidRootPart",8)
        local humanoid = character:WaitForChild("Humanoid",8)

        if not root or not humanoid then return end
        if not espObjects[target] then return end

        local data = espObjects[target]

        data.billboard.Adornee = root
        data.highlight.Adornee = character
        data.highlight.Parent = character

        updateESP()
    end

    if target.Character then
        task.spawn(attachCharacter,target.Character)
    end

    characterConnections[target] =
        target.CharacterAdded:Connect(attachCharacter)
end

-- UPDATE ESP

updateESP = function()
    local myCharacter = player.Character

    local myRoot = myCharacter and
        myCharacter:FindFirstChild("HumanoidRootPart")

    for target,data in pairs(espObjects) do
        local character = target.Character

        local root = character and
            character:FindFirstChild("HumanoidRootPart")

        local humanoid = character and
            character:FindFirstChildOfClass("Humanoid")

        local alive = myRoot
            and root
            and humanoid
            and humanoid.Health > 0

        -- Team Check on: teammates get no ESP
        local isTeammate = combatStates["Team Check"] == true
            and player.Team ~= nil
            and target.Team == player.Team

        local master = (alive and states["ESP Players"] == true and not isTeammate) == true

        data.billboard.Enabled = master == true

        data.nameLabel.Visible =
            master and states["Name ESP"] == true

        data.distanceLabel.Visible =
            master and states["Distance ESP"] == true

        data.box.Visible =
            master and states["Box ESP"] == true

        data.teamLabel.Visible =
            master and states["Show Team"] == true

        data.highlight.Enabled =
            master and states["Highlight"] == true

        if alive then
            local distance =
                (myRoot.Position-root.Position).Magnitude

            data.nameLabel.Text = target.DisplayName

            data.distanceLabel.Text =
                tostring(math.floor(distance+0.5)).." studs"

            data.teamLabel.Text =
                target.Team and target.Team.Name or "No Team"

            -- Wall Check on: green = visible, red = behind a wall
            local espColor = C.green

            if combatStates["Wall Check"] then
                local head = character:FindFirstChild("Head") or root

                if not isVisible(head, character) then
                    espColor = C.red
                end
            end

            data.highlight.FillColor = espColor
            data.highlight.OutlineColor = espColor
            data.distanceLabel.TextColor3 = espColor

            local boxStroke = data.box:FindFirstChildOfClass("UIStroke")
            if boxStroke then boxStroke.Color = espColor end
        end
    end
end

-- PLAYER EVENTS

for _,target in ipairs(Players:GetPlayers()) do
    createESP(target)
end

Players.PlayerAdded:Connect(createESP)

Players.PlayerRemoving:Connect(function(target)
    removeESP(target)

    if characterConnections[target] then
        characterConnections[target]:Disconnect()
        characterConnections[target] = nil
    end
end)

player.CharacterAdded:Connect(function()
    task.wait(0.5)
    updateESP()
end)

RunService.Heartbeat:Connect(updateESP)

-- AIMBOT (smooth lock to whoever you move toward)

local AIM_PART = "Head"
local AIM_SPEED = 12         -- lock speed: 4 = very smooth, 12 = smooth, 25 = snappy
local AIM_FOV = 300          -- how far (pixels) from your cursor/crosshair it can grab someone
local AIM_MAX_DIST = 1000    -- max range in studs
local SWITCH_BIAS = 0.75     -- 1 = switch instantly, lower = harder to leave current target

local aiming = false
local lockedPlayer = nil

UIS.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton2 then
        aiming = true
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton2 then
        aiming = false
        lockedPlayer = nil
    end
end)

-- returns the aim part and its screen distance from the cursor, or nil if not a valid target
local function evaluate(p, cam, mousePos)
    if p == player or not p.Character then return nil end

    if combatStates["Team Check"] and player.Team ~= nil and p.Team == player.Team then
        return nil
    end

    local hum = p.Character:FindFirstChildOfClass("Humanoid")
    local part = p.Character:FindFirstChild(AIM_PART)
    if not hum or hum.Health <= 0 or not part then return nil end

    if (part.Position - cam.CFrame.Position).Magnitude > AIM_MAX_DIST then return nil end

    local pos, onScreen = cam:WorldToViewportPoint(part.Position)
    if not onScreen then return nil end

    local d = (Vector2.new(pos.X, pos.Y) - mousePos).Magnitude
    if d > AIM_FOV then return nil end

    -- players behind walls are always skipped, so it locks onto someone else
    if not isVisible(part, p.Character) then
        return nil
    end

    return part, d
end

-- picks whoever is closest to your cursor right now
local function pickTarget(cam, mousePos)
    local bestPlayer, bestScore = nil, math.huge

    for _,p in ipairs(Players:GetPlayers()) do
        local part, d = evaluate(p, cam, mousePos)

        if part then
            -- current target gets a bonus so it doesn't flicker between two close players
            local score = (p == lockedPlayer) and d * SWITCH_BIAS or d

            if score < bestScore then
                bestScore = score
                bestPlayer = p
            end
        end
    end

    return bestPlayer
end

RunService.RenderStepped:Connect(function(dt)
    if not combatStates["Aimbot"] then
        lockedPlayer = nil
        return
    end

    local touchOnly = UIS.TouchEnabled and not UIS.MouseEnabled
    if not (aiming or touchOnly) then
        lockedPlayer = nil
        return
    end

    local cam = workspace.CurrentCamera
    local mousePos = UIS:GetMouseLocation()

    -- re-picked every frame: move toward another player and it switches to them
    lockedPlayer = pickTarget(cam, mousePos)

    if lockedPlayer and lockedPlayer.Character then
        local part = lockedPlayer.Character:FindFirstChild(AIM_PART)

        if part then
            local goal = CFrame.new(cam.CFrame.Position, part.Position)

            -- frame-rate independent smoothing
            local alpha = 1 - math.exp(-AIM_SPEED * dt)
            cam.CFrame = cam.CFrame:Lerp(goal, alpha)
        end
    end
end)

-- START

switchPage("Home")
refreshMaster()

print("WESTY V6 BIG MASTER ESP LOADED!")
