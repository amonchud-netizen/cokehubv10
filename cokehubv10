
--[[
    COKE HUB V7
    Automatic Game Detection
    Fly Category
    Mobile + PC Fly
    Custom Game Features
    Unknown Game Basic Features
    GEF Special Features
]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local MarketplaceService = game:GetService("MarketplaceService")
local Lighting = game:GetService("Lighting")
local CoreGui = game:GetService("CoreGui")

local LP = Players.LocalPlayer
local PlayerGui = LP:WaitForChild("PlayerGui")

-- CLEAN OLD GUI
for _, name in ipairs({"CokeLoading", "CokeFlyControls"}) do
    local old = PlayerGui:FindFirstChild(name)
    if old then old:Destroy() end
end

local WindUI = loadstring(game:HttpGet(
    "https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"
))()

-- GAME DETECTION
local GameId = game.PlaceId
local GameName = "Unknown Game"

local success, info = pcall(function()
    return MarketplaceService:GetProductInfo(GameId)
end)

if success and info then
    GameName = info.Name
end

-- GAME DATABASE
local GameDatabase = {
    [2753915549] = {
        Name = "Blox Fruits",
        Scripts = {
            {
                Name = "Redz Hub",
                Description = "Blox Fruits Hub",
                Callback = function()
                    WindUI:Notify({
                        Title = "Redz Hub",
                        Content = "Configura una fuente verificada.",
                        Duration = 4
                    })
                end
            }
        }
    },

    [15135285305] = {
        Name = "GEF",
        Scripts = {
            {
                Name = "GEF Info",
                Description = "Features especiales de GEF",
                Callback = function()
                    WindUI:Notify({
                        Title = "GEF Detected",
                        Content = "Features especiales activadas",
                        Duration = 3
                    })
                end
            }
        }
    }
}

local CurrentGame = GameDatabase[GameId]
local IsGEF = CurrentGame and CurrentGame.Name == "GEF"
local IsUnknown = not CurrentGame

-- CHARACTER
local Character
local Humanoid
local RootPart

local Flying = false
local Descending = false
local Ascending = false
local FlySpeed = 50

local BodyVelocity
local BodyGyro
local FlyConnection

local OldAutoRotate = true
local OldPlatformStand = false

-- GEF STATES
local Fullbright = false
local OriginalBrightness
local OriginalClockTime
local OriginalFog
local OriginalGlobalShadows

local function GetCharacter()
    Character = LP.Character or LP.CharacterAdded:Wait()
    Humanoid = Character:WaitForChild("Humanoid")
    RootPart = Character:WaitForChild("HumanoidRootPart")
end

GetCharacter()

-- MOBILE FLY BUTTONS
local FlyGui = Instance.new("ScreenGui")
FlyGui.Name = "CokeFlyControls"
FlyGui.ResetOnSpawn = false
FlyGui.Enabled = false
FlyGui.Parent = PlayerGui

local function MakeFlyButton(name, text, position)
    local button = Instance.new("TextButton")
    button.Name = name
    button.Size = UDim2.fromOffset(65, 55)
    button.Position = position
    button.BackgroundColor3 = Color3.fromRGB(145, 0, 0)
    button.TextColor3 = Color3.new(1, 1, 1)
    button.Text = text
    button.TextSize = 19
    button.Font = Enum.Font.GothamBold
    button.Parent = FlyGui

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 12)
    corner.Parent = button

    return button
end

local UpButton = MakeFlyButton(
    "Ascend",
    "▲",
    UDim2.new(1, -90, 0.55, -65)
)

local DownButton = MakeFlyButton(
    "Descend",
    "▼",
    UDim2.new(1, -90, 0.55, 5)
)

UpButton.MouseButton1Down:Connect(function()
    Ascending = true
end)

UpButton.MouseButton1Up:Connect(function()
    Ascending = false
end)

UpButton.MouseLeave:Connect(function()
    Ascending = false
end)

DownButton.MouseButton1Down:Connect(function()
    Descending = true
end)

DownButton.MouseButton1Up:Connect(function()
    Descending = false
end)

DownButton.MouseLeave:Connect(function()
    Descending = false
end)

-- STOP FLY
local function StopFly()
    Flying = false
    Ascending = false
    Descending = false
    FlyGui.Enabled = false

    if FlyConnection then
        FlyConnection:Disconnect()
        FlyConnection = nil
    end

    if BodyVelocity then
        BodyVelocity:Destroy()
        BodyVelocity = nil
    end

    if BodyGyro then
        BodyGyro:Destroy()
        BodyGyro = nil
    end

    if Humanoid then
        Humanoid.PlatformStand = OldPlatformStand
        Humanoid.AutoRotate = OldAutoRotate

        if Humanoid.Health > 0 then
            Humanoid:ChangeState(
                Enum.HumanoidStateType.GettingUp
            )
        end
    end
end

-- START FLY
local function StartFly()
    if Flying then return end

    GetCharacter()

    if not Humanoid or not RootPart then return end

    Flying = true

    OldAutoRotate = Humanoid.AutoRotate
    OldPlatformStand = Humanoid.PlatformStand

    Humanoid.PlatformStand = true
    Humanoid.AutoRotate = false

    FlyGui.Enabled = UIS.TouchEnabled

    BodyVelocity = Instance.new("BodyVelocity")
    BodyVelocity.MaxForce = Vector3.new(1e7, 1e7, 1e7)
    BodyVelocity.P = 30000
    BodyVelocity.Velocity = Vector3.zero
    BodyVelocity.Parent = RootPart

    BodyGyro = Instance.new("BodyGyro")
    BodyGyro.MaxTorque = Vector3.new(1e7, 1e7, 1e7)
    BodyGyro.P = 30000
    BodyGyro.D = 1000
    BodyGyro.Parent = RootPart

    FlyConnection = RunService.RenderStepped:Connect(function()
        if not Flying or not RootPart or not Humanoid
            or Humanoid.Health <= 0 then
            StopFly()
            return
        end

        local cam = workspace.CurrentCamera
        if not cam then return end

        local move = Humanoid.MoveDirection
        local vertical = 0

        if UIS:IsKeyDown(Enum.KeyCode.Space) or Ascending then
            vertical = 1
        end

        if UIS:IsKeyDown(Enum.KeyCode.LeftControl) or Descending then
            vertical = -1
        end

        BodyVelocity.Velocity =
            move * FlySpeed +
            Vector3.new(0, vertical * FlySpeed, 0)

        BodyGyro.CFrame = cam.CFrame
    end)
end

-- RESPAWN
LP.CharacterAdded:Connect(function()
    StopFly()
    task.wait(0.7)
    GetCharacter()
end)

-- LOADING SCREEN
local LoadingGui = Instance.new("ScreenGui")
LoadingGui.Name = "CokeLoading"
LoadingGui.ResetOnSpawn = false
LoadingGui.Parent = PlayerGui

local Main = Instance.new("Frame")
Main.Size = UDim2.fromOffset(300, 160)
Main.Position = UDim2.new(0.5, -150, 0.5, -80)
Main.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
Main.Parent = LoadingGui

Instance.new("UICorner", Main).CornerRadius =
    UDim.new(0, 14)

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 40)
Title.BackgroundTransparency = 1
Title.Text = "COKE HUB V7"
Title.TextColor3 = Color3.fromRGB(255, 60, 60)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 23
Title.Parent = Main

local Status = Instance.new("TextLabel")
Status.Position = UDim2.fromOffset(0, 43)
Status.Size = UDim2.new(1, 0, 0, 25)
Status.BackgroundTransparency = 1
Status.Text = "Presiona para comenzar"
Status.TextColor3 = Color3.new(1, 1, 1)
Status.Font = Enum.Font.Gotham
Status.TextSize = 13
Status.Parent = Main

local BarBackground = Instance.new("Frame")
BarBackground.Position = UDim2.fromOffset(20, 105)
BarBackground.Size = UDim2.new(1, -40, 0, 12)
BarBackground.BackgroundColor3 = Color3.fromRGB(55, 55, 55)
BarBackground.Parent = Main

Instance.new("UICorner", BarBackground).CornerRadius =
    UDim.new(1, 0)

local Bar = Instance.new("Frame")
Bar.Size = UDim2.new(0, 0, 1, 0)
Bar.BackgroundColor3 = Color3.fromRGB(220, 20, 35)
Bar.Parent = BarBackground

Instance.new("UICorner", Bar).CornerRadius =
    UDim.new(1, 0)

local StartButton = Instance.new("TextButton")
StartButton.Position = UDim2.fromOffset(20, 125)
StartButton.Size = UDim2.new(1, -40, 0, 28)
StartButton.BackgroundColor3 = Color3.fromRGB(170, 0, 0)
StartButton.Text = "START SCRIPT"
StartButton.TextColor3 = Color3.new(1, 1, 1)
StartButton.Font = Enum.Font.GothamBold
StartButton.TextSize = 13
StartButton.Parent = Main

Instance.new("UICorner", StartButton).CornerRadius =
    UDim.new(0, 7)

-- CREATE HUB
local function CreateHub()

    local Window = WindUI:CreateWindow({
        Title = "Coke Hub V7",
        Author = "Game Detection",
        Icon = "cup-soda",
        Theme = "Dark",
        Size = UDim2.fromOffset(360, 400),
        ToggleKey = Enum.KeyCode.RightControl,

        OpenButton = {
            Title = "Coke Hub",
            Icon = "cup-soda",
            CornerRadius = UDim.new(1, 0),
            StrokeThickness = 2,
            Enabled = true,
            Draggable = true,
            OnlyMobile = false,

            Color = ColorSequence.new(
                Color3.fromHex("#FF0000"),
                Color3.fromHex("#8B0000")
            )
        }
    })

    -- FEATURES TAB
    local FeaturesTab = Window:Tab({
        Title = "Features",
        Icon = "zap"
    })

    -- FLY CATEGORY
    FeaturesTab:Section({
        Title = "Fly"
    })

    FeaturesTab:Toggle({
        Title = "Fly",
        Desc = "Mobile + PC Flight",
        Value = false,

        Callback = function(value)
            if value then
                StartFly()
            else
                StopFly()
            end
        end
    })

    FeaturesTab:Slider({
        Title = "Fly Speed",
        Desc = "Flight speed",
        Step = 5,

        Value = {
            Min = 10,
            Max = 200,
            Default = 50
        },

        Callback = function(value)
            FlySpeed = value
        end
    })

    -- CUSTOM GAMES (EXCEPT GEF)
    if CurrentGame and not IsGEF then

        FeaturesTab:Section({
            Title = "Basic"
        })

        FeaturesTab:Slider({
            Title = "Walk Speed",
            Desc = "Movement speed",
            Step = 5,

            Value = {
                Min = 16,
                Max = 200,
                Default = 16
            },

            Callback = function(value)
                if Humanoid then
                    Humanoid.WalkSpeed = value
                end
            end
        })
    end

    -- GEF FEATURES
    if IsGEF then

        FeaturesTab:Section({
            Title = "GEF Features"
        })

        local HitAura = false
        local ESPGEFs = false
        local ESPMoney = false
        local BringAll = false
        local BringRange = 50

        local HitAuraConnection
        local BringConnection

        local ESPFolder = Instance.new("Folder")
        ESPFolder.Name = "CokeESP"
        ESPFolder.Parent = CoreGui

        local function ClearESP()
            for _, v in pairs(ESPFolder:GetChildren()) do
                v:Destroy()
            end
        end

        local function CreateESP(obj, color, text)
            if not obj then return end

            local part =
                obj:IsA("Model") and
                (obj.PrimaryPart or
                obj:FindFirstChildWhichIsA("BasePart"))
                or obj

            if not part then return end

            local highlight = Instance.new("Highlight")
            highlight.Adornee = obj
            highlight.FillColor = color
            highlight.OutlineColor = color
            highlight.FillTransparency = 0.55
            highlight.OutlineTransparency = 0
            highlight.Parent = ESPFolder

            local billboard = Instance.new("BillboardGui")
            billboard.Adornee = part
            billboard.Size = UDim2.new(0, 110, 0, 28)
            billboard.StudsOffset = Vector3.new(0, 3.2, 0)
            billboard.AlwaysOnTop = true
            billboard.Parent = ESPFolder

            local label = Instance.new("TextLabel")
            label.Size = UDim2.new(1, 0, 1, 0)
            label.BackgroundTransparency = 1
            label.Text = text or obj.Name
            label.TextColor3 = color
            label.TextStrokeTransparency = 0.25
            label.Font = Enum.Font.GothamBold
            label.TextSize = 13
            label.Parent = billboard
        end

        -- FULLBRIGHT
        FeaturesTab:Toggle({
            Title = "Fullbright / Always Day",
            Desc = "Ilumina todo el mapa",
            Value = false,

            Callback = function(value)
                Fullbright = value

                if value then
                    OriginalBrightness = Lighting.Brightness
                    OriginalClockTime = Lighting.ClockTime
                    OriginalFog = Lighting.FogEnd
                    OriginalGlobalShadows = Lighting.GlobalShadows

                    Lighting.Brightness = 2
                    Lighting.ClockTime = 14
                    Lighting.FogEnd = 100000
                    Lighting.GlobalShadows = false
                else
                    if OriginalBrightness ~= nil then
                        Lighting.Brightness = OriginalBrightness
                    end

                    if OriginalClockTime ~= nil then
                        Lighting.ClockTime = OriginalClockTime
                    end

                    if OriginalFog ~= nil then
                        Lighting.FogEnd = OriginalFog
                    end

                    if OriginalGlobalShadows ~= nil then
                        Lighting.GlobalShadows = OriginalGlobalShadows
                    end
                end
            end
        })

        -- ESP GEFS
        FeaturesTab:Toggle({
            Title = "ESP GEFs",
            Desc = "Resalta todos los GEFs",
            Value = false,

            Callback = function(value)
                ESPGEFs = value

                if not value and not ESPMoney then
                    ClearESP()
                end

                if value then
                    task.spawn(function()
                        while ESPGEFs do
                            pcall(function()
                                local gefs = workspace:FindFirstChild("GEFs")

                                if gefs then
                                    for _, v in pairs(gefs:GetChildren()) do
                                        if not ESPFolder:FindFirstChild(v.Name .. "_ESP") then
                                            CreateESP(
                                                v,
                                                Color3.fromRGB(255, 40, 40),
                                                "GEF"
                                            )
                                        end
                                    end
                                end
                            end)

                            task.wait(1.2)
                        end

                        if not ESPMoney then
                            ClearESP()
                        end
                    end)
                end
            end
        })

        -- ESP MONEY
        FeaturesTab:Toggle({
            Title = "ESP Money / Pickups",
            Desc = "Resalta dinero y objetos",
            Value = false,

            Callback = function(value)
                ESPMoney = value

                if not value and not ESPGEFs then
                    ClearESP()
                end

                if value then
                    task.spawn(function()
                        while ESPMoney do
                            pcall(function()
                                local pickups = workspace:FindFirstChild("Pickups")

                                if pickups then
                                    for _, v in pairs(pickups:GetChildren()) do
                                        CreateESP(
                                            v,
                                            Color3.fromRGB(50, 255, 80),
                                            v.Name
                                        )
                                    end
                                end
                            end)

                            task.wait(1.5)
                        end

                        if not ESPGEFs then
                            ClearESP()
                        end
                    end)
                end
            end
        })

        -- HIT AURA
        FeaturesTab:Toggle({
            Title = "Hit Aura",
            Desc = "Ataca GEFs cercanos automáticamente",
            Value = false,

            Callback = function(value)
                HitAura = value

                if HitAuraConnection then
                    HitAuraConnection:Disconnect()
                    HitAuraConnection = nil
                end

                if value then
                    HitAuraConnection = RunService.Heartbeat:Connect(function()
                        pcall(function()
                            local gefs = workspace:FindFirstChild("GEFs")

                            if gefs and RootPart then
                                for _, v in pairs(gefs:GetChildren()) do
                                    local part =
                                        v:IsA("Model") and
                                        (v.PrimaryPart or
                                        v:FindFirstChildWhichIsA("BasePart"))
                                        or v

                                    if part then
                                        local dist =
                                            (part.Position - RootPart.Position).Magnitude

                                        if dist <= 18 then
                                            local tool =
                                                Character and
                                                Character:FindFirstChildOfClass("Tool")

                                            if tool then
                                                tool:Activate()
                                            end
                                        end
                                    end
                                end
                            end
                        end)
                    end)
                end
            end
        })

        -- BRING RANGE
        FeaturesTab:Slider({
            Title = "Bring Range",
            Desc = "Rango para atraer objetos",
            Step = 5,

            Value = {
                Min = 10,
                Max = 150,
                Default = 50
            },

            Callback = function(value)
                BringRange = value
            end
        })

        -- BRING ALL
        FeaturesTab:Toggle({
            Title = "Bring All",
            Desc = "Atrae todos los objetos en el rango",
            Value = false,

            Callback = function(value)
                BringAll = value

                if BringConnection then
                    BringConnection:Disconnect()
                    BringConnection = nil
                end

                if value then
                    BringConnection = RunService.Heartbeat:Connect(function()
                        pcall(function()
                            local pickups = workspace:FindFirstChild("Pickups")

                            if pickups and RootPart then
                                for _, v in pairs(pickups:GetChildren()) do
                                    local part =
                                        v:IsA("Model") and
                                        (v.PrimaryPart or
                                        v:FindFirstChildWhichIsA("BasePart"))
                                        or v

                                    if part then
                                        local dist =
                                            (part.Position - RootPart.Position).Magnitude

                                        if dist <= BringRange and dist > 3 then
                                            part.CFrame =
                                                RootPart.CFrame *
                                                CFrame.new(0, 2.5, -2)
                                        end
                                    end
                                end
                            end
                        end)
                    end)
                end
            end
        })

        -- TELEPORT NEAREST PICKUP
        FeaturesTab:Button({
            Title = "Teleport to nearest Pickup",
            Desc = "Te teletransporta al item más cercano",

            Callback = function()
                pcall(function()
                    local pickups = workspace:FindFirstChild("Pickups")

                    if pickups and RootPart then
                        local closest, dist = nil, math.huge

                        for _, v in pairs(pickups:GetChildren()) do
                            local part =
                                v:IsA("Model") and
                                (v.PrimaryPart or
                                v:FindFirstChildWhichIsA("BasePart"))
                                or v

                            if part then
                                local d =
                                    (part.Position - RootPart.Position).Magnitude

                                if d < dist then
                                    dist = d
                                    closest = part
                                end
                            end
                        end

                        if closest then
                            RootPart.CFrame =
                                closest.CFrame + Vector3.new(0, 3, 0)
                        end
                    end
                end)
            end
        })
    end

    -- UNKNOWN GAME FEATURES
    if IsUnknown then

        FeaturesTab:Section({
            Title = "Basic Features"
        })

        FeaturesTab:Slider({
            Title = "Walk Speed",
            Desc = "Movement speed",
            Step = 5,

            Value = {
                Min = 16,
                Max = 200,
                Default = 16
            },

            Callback = function(value)
                if Humanoid then
                    Humanoid.WalkSpeed = value
                end
            end
        })

        FeaturesTab:Slider({
            Title = "Jump Power",
            Desc = "Jump height",
            Step = 5,

            Value = {
                Min = 50,
                Max = 200,
                Default = 50
            },

            Callback = function(value)
                if Humanoid then
                    Humanoid.UseJumpPower = true
                    Humanoid.JumpPower = value
                end
            end
        })

        -- BASIC ESP
        local BasicESP = Instance.new("Folder")
        BasicESP.Name = "CokeBasicESP"
        BasicESP.Parent = CoreGui

        local ESPEnabled = false

        FeaturesTab:Toggle({
            Title = "ESP Players",
            Desc = "Resalta otros jugadores",
            Value = false,

            Callback = function(value)
                ESPEnabled = value

                for _, v in pairs(BasicESP:GetChildren()) do
                    v:Destroy()
                end

                if value then
                    task.spawn(function()
                        while ESPEnabled do
                            for _, v in pairs(BasicESP:GetChildren()) do
                                v:Destroy()
                            end

                            for _, plr in pairs(Players:GetPlayers()) do
                                if plr ~= LP and plr.Character then
                                    local highlight = Instance.new("Highlight")
                                    highlight.Adornee = plr.Character
                                    highlight.FillColor = Color3.fromRGB(0, 170, 255)
                                    highlight.OutlineColor = Color3.fromRGB(0, 170, 255)
                                    highlight.FillTransparency = 0.6
                                    highlight.Parent = BasicESP
                                end
                            end

                            task.wait(1.5)
                        end

                        for _, v in pairs(BasicESP:GetChildren()) do
                            v:Destroy()
                        end
                    end)
                end
            end
        })
    end

    -- SCRIPTS TAB
    local ScriptsTab = Window:Tab({
        Title = "Scripts",
        Icon = "code"
    })

    if CurrentGame then
        ScriptsTab:Paragraph({
            Title = CurrentGame.Name,
            Desc = "Compatible scripts"
        })

        for _, scriptInfo in ipairs(CurrentGame.Scripts) do
            ScriptsTab:Button({
                Title = scriptInfo.Name,
                Desc = scriptInfo.Description,
                Callback = scriptInfo.Callback
            })
        end
    else
        ScriptsTab:Paragraph({
            Title = "No Custom Scripts",
            Desc = "Este juego todavía no tiene scripts personalizados."
        })
    end

    -- GAME INFO TAB
    local InfoTab = Window:Tab({
        Title = "Game Info",
        Icon = "gamepad-2"
    })

    InfoTab:Paragraph({
        Title = GameName,
        Desc = "Game ID: " .. tostring(GameId)
    })

    if IsGEF then
        InfoTab:Paragraph({
            Title = "GEF Detected ✓",
            Desc = "Features especiales activadas"
        })
    elseif IsUnknown then
        InfoTab:Paragraph({
            Title = "Unknown Game",
            Desc = "Basic Features activadas"
        })
    else
        InfoTab:Paragraph({
            Title = "Custom Game Detected ✓",
            Desc = "Features personalizadas activadas"
        })
    end

    FeaturesTab:Select()

    return Window
end

-- START PROCESS
local Started = false

StartButton.MouseButton1Click:Connect(function()
    if Started then return end

    Started = true
    StartButton.Visible = false

    Status.Text = "Preparando Coke Hub..."

    for i = 1, 100 do
        Bar.Size = UDim2.new(i / 100, 0, 1, 0)
        Status.Text = "Cargando... " .. i .. "%"
        task.wait(0.01)
    end

    Status.Text = "Finalizando..."

    local success, result = pcall(CreateHub)

    if not success then
        Status.Text = "Error: " .. tostring(result)
        StartButton.Visible = true
        Started = false
        warn("Coke Hub Error:", result)
        return
    end

    task.wait(0.15)
    LoadingGui:Destroy()

    local msg = "Features cargadas correctamente!"

    if IsGEF then
        msg = "GEF Features + Fly cargadas!"
    elseif IsUnknown then
        msg = "Basic Features + Fly cargadas!"
    else
        msg = "Custom Game + Fly cargados!"
    end

    WindUI:Notify({
        Title = "Coke Hub V7",
        Content = msg,
        Duration = 3
    })

    print("Coke Hub V7 loaded!")
    print("Game: " .. GameName)
    print("ID: " .. tostring(GameId))
end)

print("Coke Hub V7 initialized")
