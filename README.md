_G.AutoRejoin = true
_G.AutoRestart = true
_G.AutoSkip = true

shared.SpaceHubDirectMacroStarting = true
local TDS = shared.TDSTable
if not TDS or not TDS.LibraryReady then
    TDS = loadstring(game:HttpGet("https://f.spacehub.wtf/TDS/Loader.lua"))()
end

TDS:Loadout("Farm", "Crook Boss", "Minigunner", "Boomerang", "None")
TDS:Mode("Hardcore")
TDS:GameInfo("Wretched Front", {"Quarantine","Limitation","Committed","Glass"})
TDS:Place("Farm", 21.40685272216797, 0.9906361103057861, 31.338069915771484)
TDS:Ready()


-- [ Wave 1 ] --
TDS:Place("Farm", 21.718433380126953, 1.0266554355621338, 34.86433029174805)
TDS:Place("Farm", 17.66904067993164, 1.1399016380310059, 36.23112106323242)
TDS:Upgrade(1)
TDS:Place("Farm", 20.596309661865234, 1.0545164346694946, 38.22177505493164)

-- [ Wave 2 ] --
TDS:Place("Farm", 14.398491859436035, 1.221006155014038, 34.87642288208008)
TDS:Place("Boomerang", 9.626405715942383, 0.6855677962303162, 18.131237030029297)

-- [ Wave 3 ] --
TDS:Upgrade(6)

-- [ Wave 4 ] --
TDS:Upgrade(2)
TDS:Upgrade(4)
TDS:Upgrade(3)
TDS:Upgrade(5)
TDS:Place("Farm", 10.883416175842285, 1.2898993492126465, 35.29575729370117)
TDS:Upgrade(7)

-- [ Wave 5 ] --
TDS:Place("Farm", 11.377335548400879, 1.2878504991531372, 39.136077880859375)
TDS:Upgrade(8)
TDS:Upgrade(1)

-- [ Wave 6 ] --
TDS:Upgrade(2)
TDS:Upgrade(4)

-- [ Wave 7 ] --
TDS:Upgrade(3)
TDS:Upgrade(5)
TDS:Upgrade(6)

-- [ Wave 8 ] --
TDS:Upgrade(8)
TDS:Upgrade(7)
TDS:Upgrade(1)

-- [ Wave 9 ] --
TDS:Upgrade(2)
TDS:Upgrade(4)

-- [ Wave 10 ] --
TDS:Upgrade(6)
TDS:Place("Farm", 8.339035034179688, 1.3645851612091064, 40.9527587890625)
TDS:Upgrade(9)
TDS:Upgrade(9)

-- [ Wave 11 ] --
TDS:Upgrade(3)
TDS:Upgrade(5)
TDS:Upgrade(7)

-- [ Wave 12 ] --
TDS:Upgrade(8)
TDS:Upgrade(9)
TDS:Place("Crook Boss", 6.479571342468262, 1.388507604598999, 27.728153228759766)

-- [ Wave 13 ] --
TDS:Upgrade(10)
TDS:Upgrade(10)

-- [ Wave 14 ] --
TDS:Place("Farm", 7.344280242919922, 1.3525846004486084, 35.37396240234375)
TDS:Upgrade(11)
TDS:Upgrade(11)
TDS:Upgrade(11)

-- [ Wave 15 ] --
TDS:Upgrade(6)
TDS:Place("Minigunner", 9.54898452758789, 1.1485222578048706, 21.170249938964844)
TDS:Upgrade(12)
TDS:Upgrade(12)

-- [ Wave 16 ] --
TDS:Place("Minigunner", 6.649881362915039, 1.3001842498779297, 22.085020065307617)
TDS:Upgrade(13)
TDS:Upgrade(13)
TDS:Place("Minigunner", 7.897899627685547, 0.4069439172744751, 15.577875137329102)
TDS:Upgrade(14)

-- [ Wave 17 ] --
TDS:Upgrade(14)
TDS:Place("Minigunner", 6.727303504943848, 0.9503169655799866, 19.04600715637207)
TDS:Upgrade(15)
TDS:Upgrade(15)

-- [ Wave 19 ] --
TDS:Upgrade(15)
TDS:Place("Crook Boss", 3.439556121826172, 1.4175018072128296, 27.72815704345703)
TDS:Place("Crook Boss", 0.39955615997314453, 1.4463794231414795, 27.72815704345703)
TDS:Upgrade(16)
TDS:Upgrade(17)

-- [ Wave 20 ] --
TDS:Upgrade(17)
TDS:Upgrade(16)

-- [ Wave 21 ] --
TDS:Upgrade(14)

-- [ Wave 22 ] --
TDS:Upgrade(13)

-- [ Wave 23 ] --
TDS:Upgrade(12)

-- [ Wave 25 ] --
TDS:Upgrade(10)

-- [[ END OF STRATEGY ]]
