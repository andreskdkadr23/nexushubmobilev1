--[[
    NEXUS HUB - UNIVERSAL V8.0 (MOBILE & PC)
    KEY: versaotestev1
]]

local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield' ))()

local Window = Rayfield:CreateWindow({
   Name = "NEXUS HUB | UNIVERSAL",
   LoadingTitle = "Carregando Mobile...",
   LoadingSubtitle = "by Manus",
   ConfigurationSaving = { Enabled = false },
   KeySystem = true,
   KeySettings = {
      Title = "NEXUS HUB - AUTH",
      Subtitle = "Key: versaotestev1",
      Note = "Use em qualquer executor!",
      Key = {"versaotestev1"}
   }
})

local Config = {
    Aimbot = false,
    GrudeNivel = "Fraco (Disfarçado)",
    TeamCheck = true,
    ESP = false,
    Hitbox = false,
    HitboxSize = 15
}

local XitTab = Window:CreateTab("Xit", 4483362458)
local ServerTab = Window:CreateTab("Servidor", 4483362458)
local ConfigTab = Window:CreateTab("Configurações", 4483362458)

XitTab:CreateToggle({
   Name = "Ativar Aimbot Automático",
   CurrentValue = false,
   Callback = function(Value) Config.Aimbot = Value end,
})

XitTab:CreateDropdown({
   Name = "Intensidade do Grude",
   Options = {"Fraco (Disfarçado)", "Médio", "Forte (Gruda Muito)"},
   CurrentOption = {"Fraco (Disfarçado)"},
   Callback = function(Option) Config.GrudeNivel = Option[1] end,
})

XitTab:CreateToggle({
   Name = "Ativar ESP Global",
   CurrentValue = false,
   Callback = function(Value) Config.ESP = Value end,
})

XitTab:CreateToggle({
   Name = "Hitbox Expander",
   CurrentValue = false,
   Callback = function(Value) Config.Hitbox = Value end,
})

XitTab:CreateSlider({
   Name = "Tamanho da Hitbox",
   Range = {2, 30},
   Increment = 1,
   CurrentValue = 15,
   Callback = function(Value) Config.HitboxSize = Value end,
})

ServerTab:CreateButton({
   Name = "Rejoin",
   Callback = function() game:GetService("TeleportService"):Teleport(game.PlaceId, game.Players.LocalPlayer) end,
})

ConfigTab:CreateButton({
   Name = "FPS Booster",
   Callback = function()
      pcall(function()
         settings().Rendering.QualityLevel = Enum.QualityLevel.Level01
         for _, v in pairs(game:GetDescendants()) do
            if v:IsA("BasePart") then v.Material = Enum.Material.SmoothPlastic end
            if v:IsA("Decal") or v:IsA("Texture") then v:Destroy() end
         end
      end)
   end,
})

game:GetService("RunService").RenderStepped:Connect(function()
    if Config.Aimbot then
        local Target = nil
        local ShortestDist = math.huge
        for _, v in pairs(game.Players:GetPlayers()) do
            if v ~= game.Players.LocalPlayer and v.Character and v.Character:FindFirstChild("Head") and v.Character.Humanoid.Health > 0 then
                if Config.TeamCheck and v.Team == game.Players.LocalPlayer.Team then continue end
                local Pos, OnScreen = workspace.CurrentCamera:WorldToViewportPoint(v.Character.Head.Position)
                if OnScreen then
                    local Dist = (Vector2.new(Pos.X, Pos.Y) - Vector2.new(workspace.CurrentCamera.ViewportSize.X/2, workspace.CurrentCamera.ViewportSize.Y/2)).Magnitude
                    if Dist < ShortestDist then
                        Target = v
                        ShortestDist = Dist
                    end
                end
            end
        end
        if Target then
            local Smooth = 0.015
            if Config.GrudeNivel == "Médio" then Smooth = 0.07
            elseif Config.GrudeNivel == "Forte (Gruda Muito)" then Smooth = 0.4 end
            local TargetCFrame = CFrame.new(workspace.CurrentCamera.CFrame.Position, Target.Character.Head.Position)
            workspace.CurrentCamera.CFrame = workspace.CurrentCamera.CFrame:Lerp(TargetCFrame, Smooth)
        end
    end

    for _, v in pairs(game.Players:GetPlayers()) do
        if v ~= game.Players.LocalPlayer and v.Character and v.Character:FindFirstChild("HumanoidRootPart") then
            local isEnemy = not Config.TeamCheck or v.Team ~= game.Players.LocalPlayer.Team
            local Highlight = v.Character:FindFirstChild("NexusGlobal")
            if Config.ESP and isEnemy and v.Character.Humanoid.Health > 0 then
                if not Highlight then
                    Highlight = Instance.new("Highlight", v.Character)
                    Highlight.Name = "NexusGlobal"
                    Highlight.FillColor = Color3.fromRGB(255, 0, 0)
                end
                Highlight.Enabled = true
            elseif Highlight then
                Highlight.Enabled = false
            end
            if Config.Hitbox and isEnemy then
                v.Character.HumanoidRootPart.Size = Vector3.new(Config.HitboxSize, Config.HitboxSize, Config.HitboxSize)
                v.Character.HumanoidRootPart.Transparency = 0.7
                v.Character.HumanoidRootPart.CanCollide = false
            else
                if v.Character:FindFirstChild("HumanoidRootPart") then
                    v.Character.HumanoidRootPart.Size = Vector3.new(2, 2, 1)
                    v.Character.HumanoidRootPart.Transparency = 1
                end
            end
        end
    end
end)
