# Island-Skript-For-MC

command /island-gui:
    trigger:
        open chest inventory with 1 row named "Island GUI" to player
        wait 1 tick
        set slot 1 of player's current inventory to grass block named "&fIsland" with lore "&aJoin your Island!"
        set slot 3 of player's current inventory to player skull named "&fVisit" with lore "&dVisit Someone's Island!"
        set slot 5 of player's current inventory to gold block named "&fShop" with lore "&eBuy Some Block's and Items!"
        set slot 7 of player's current inventory to barrier named "&cReset" with lore "&4Reset Your Island?!"

# When a player joins the server for the first time, they receive a book
on first join:
    give player written book named "&aIsland Book" with lore "&dRight-click to open Island GUI!"

# When a player respawns, they receive a book
on respawn:
    give player written book named "&aIsland Book" with lore "&dRight-click to open Island GUI!"

# When the player right-clicks while holding the Island Book, the GUI opens
on right click:
    if player's tool is a written book named "&aIsland Book":
        cancel event
        execute player command "/island-gui"  # Opens the GUI when they right-click the book

# Handles inventory click events for the Island GUI
on inventory click:
    if name of event-inventory is "Island GUI":
        cancel event
        if clicked slot is 1:
            make player execute command "/ob join"
        if clicked slot is 3:
            open chest inventory with 1 row named "Visit Island" to player
            wait 1 tick
            set {_index} to 0
            loop all players:
                if loop-player is not player:  # Avoid showing player's own skull
                    set slot {_index} of player's current inventory to skull of loop-player named "&fVisit &a%loop-player%" with lore "&dClick to visit!"
                    add 1 to {_index}
        if clicked slot is 5:
            make player execute command "/shop"
        if clicked slot is 7:
            make console execute command "/ob clear %player%"
            make console execute command "/eco set %player% 5000"

# Handles inventory click events for the "Visit Island" GUI
on inventory click:
    if name of event-inventory is "Visit Island":
        cancel event
        if clicked item's type is skull:
            set {_playerName} to name of clicked item parsed as player
            make player execute command "/visit %{_playerName}%"
