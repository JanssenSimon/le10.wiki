Ce document contient les spécifications pour le fonctionnement interne de l’API du Jeu du 10.

Les deux sections événements ci-bas décrivent les types d'événements qui peuvent circuler entre clients et serveur. Les événements sont transmis dans des packets WebSockets. Un packet peut contenir plus d'un événement.

## Game phases
0. lobby
1. waiting (players can move seats freely during this phase)
2. bidding
3. playing
4. paused (state is saved, players cannot move seats, rejoining players will reclaim their seat and hand, new players can take the place and hand of any empty seat.)
5. done

## Types
These are type specs for network transmission only. Internal types on either ends are not defined by this document.
* **Name**
    * String of length 1-64, maybe exclude ‘\’ and other risky chars? Can’t be only whitespace.
* **Seat**
    * Integer 0-3. Player in seat 0 is always with player in seat 2; 1 with 3.
* **Team**
    * Integer 0-1. Team 0 is always players in seats 0 and 2. Team 1 is players in seats 1 and 3.
* **Bid**
    * Integer 50-100, any number in that range that is also a multiple a 5 means the player is _bidding_ that amount. Any other number means they are _passing_.
* **CardIndex**
    * String of length 2-3, consisting of the concatenation of a **CardColour** and **CardRank**.
* **CardColour**
    * String of length 1 consisting of one of {♠, ♡, ♢, ♣}, representing the colour of the card.
* **CardRank**
    * String of length 1-2 consisting of one of {5, 6, 7, 8, 9, 10, J, Q, K, A}

## Events (server → client)
* **lobbychange** when a table is opened, closed or when the players change. Only when phase: lobby.
    * tables: array of tables, each consisting of
        * name
        * ID
        * players: array of player **Name**s
* **playerjoins** when a player joins the table. Only when phase > 0.
    * name (**Name**)
    * spectator (**bool**)
* **playersits** when a player chooses a seat. Only when phase > 0.
* **playerleaves** when a player leaves the table. Only when phase > 0. Changes phase to waiting.
* **playerbids** when a player bids. Only when phase: bidding.
* **playerplays** when a player plays a card. Only when phase: playing.
    * seat (**Seat**)
    * card (**CardIndex**)
    * nextSeat (**Seat**)
* **gameend** after the winning move is played. Only when phase: done.

## Events (client → server)
* **setprofile** pour changer les champs du “profil” de joueur. Les champs sont tous facultatifs.
    * name (**Name**)
    * spectate (**bool**)
* **newtable** pour créer une nouvelle table
    * name (**Name**)
* **jointable**
    * id (**UUID**)
* **sit**
    * seat (**Seat**)
* **leavetable**
* **bid**
    * bid (**Bid**)
* **playcard**
    * card (**CardIndex**)