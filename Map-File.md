
    {
       title: Classic Diplomacy
       width: 1000
       height: 1000
       players: [
          {
             id: germany
             name: Germany
             adjective: German
          }
          ...
       ]
       victoryConditions: [
          {
             type: domination
             capturePoints: 18
          }
       ]
       territories: [
          {
             id: Kie
             title: Kiel
             region: germany
             border: x1 y1 x2 y2 ...
             coasts: [
                {
                   name: Coast
                   path: x1 y1 x2 y2 ...
                   spawnCoord: [x, y]
                }
             ]
             canal: x1 y1 x2 y2 ...
             supplyCoord: [x, y]
             spawnCoord: [x, y]
             labelCoord: [x, y]
          }
       ]
    }
