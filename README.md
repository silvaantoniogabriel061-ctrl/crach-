local Players = game:GetService("Players")
local BadgeService = game:GetService("BadgeService")

local BADGE_ID = 123456789 -- coloque o ID do seu crachá aqui
local MEU_USERID = 987654321 -- coloque o seu UserId aqui

local function darCracha(player)
    if player.UserId ~= MEU_USERID then
        local sucesso, temBadge = pcall(function()
            return BadgeService:UserHasBadgeAsync(player.UserId, BADGE_ID)
        end)

        if sucesso and not temBadge then
            pcall(function()
                BadgeService:AwardBadge(player.UserId, BADGE_ID)
            end)
        end
    end
end

Players.PlayerAdded:Connect(darCracha)

-- Para quem já está no jogo
for _, player in ipairs(Players:GetPlayers()) do
    darCracha(player)
end

