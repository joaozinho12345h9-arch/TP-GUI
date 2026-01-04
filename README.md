--[[ 
    TP GUI - Obfuscated Version 
    Target: Roube um Brainrot
]]--

local _0x5F2A = {"\103\97\109\101","\67\111\114\101\71\117\105","\83\99\114\101\101\110\71\117\105","\70\114\97\109\101","\84\101\120\116\66\111\120","\84\101\120\116\66\117\116\116\111\110","\76\111\99\97\108\80\108\97\121\101\114","\80\108\97\121\101\114\115","\72\117\109\97\110\111\105\100\82\111\111\116\80\97\114\116","\65\110\99\104\111\114\101\100"}
local L_1_ = game:GetService(_0x5F2A[8])
local L_2_ = L_1_[_0x5F2A[7]]
local L_3_ = Instance.new(_0x5F2A[3])
local L_4_ = Instance.new(_0x5F2A[4])
local L_5_ = Instance.new(_0x5F2A[5])
local L_6_ = Instance.new(_0x5F2A[6])

L_3_.Name = "\84\80\95\71\85\73"; L_3_.Parent = game:GetService(_0x5F2A[2])
L_4_.Size = UDim2.new(0, 200, 0, 120); L_4_.Position = UDim2.new(0.5, -100, 0.4, 0); L_4_.BackgroundColor3 = Color3.fromRGB(30, 30, 30); L_4_.Active = true; L_4_.Draggable = true; L_4_.Parent = L_3_
L_5_.PlaceholderText = "Player..."; L_5_.Size = UDim2.new(0.9, 0, 0, 30); L_5_.Position = UDim2.new(0.05, 0, 0.2, 0); L_5_.Parent = L_4_
L_6_.Text = "TP (20s)"; L_6_.Size = UDim2.new(0.9, 0, 0, 40); L_6_.Position = UDim2.new(0.05, 0, 0.55, 0); L_6_.BackgroundColor3 = Color3.fromRGB(80, 0, 160); L_6_.TextColor3 = Color3.new(1, 1, 1); L_6_.Parent = L_4_

local function L_7_f(L_8_arg)
    local L_9_ = nil; for _, v in pairs(L_1_:GetPlayers()) do
        if string.find(string.lower(v.Name), string.lower(L_8_arg)) or string.find(string.lower(v.DisplayName), string.lower(L_8_arg)) then
            if v ~= L_2_ then L_9_ = v; break end
        end
    end; return L_9_
end

L_6_.MouseButton1Click:Connect(function()
    local L_10_ = L_7_f(L_5_.Text)
    if L_10_ and L_10_.Character and L_10_.Character:FindFirstChild(_0x5F2A[9]) then
        local L_11_ = L_2_.Character:FindFirstChild(_0x5F2A[9])
        local L_12_ = L_10_.Character[_0x5F2A[9]]
        if L_11_ then
            L_11_.Anchored = true; L_6_.Text = "CONGELADO"; L_6_.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
            local L_13_ = tick()
            local L_14_; L_14_ = game:GetService("\82\117\110\83\101\114\118\105\99\101").Heartbeat:Connect(function()
                if tick() - L_13_ < 20 then
                    L_11_.CFrame = L_12_.CFrame * CFrame.new(0, 0, 2.5)
                else
                    L_14_:Disconnect()
                end
            end)
            task.wait(20)
            L_11_.Anchored = false; L_6_.Text = "TP (20s)"; L_6_.BackgroundColor3 = Color3.fromRGB(80, 0, 160)
        end
    else
        L_6_.Text = "Erro!"; task.wait(1); L_6_.Text = "TP (20s)"
    end
end)
