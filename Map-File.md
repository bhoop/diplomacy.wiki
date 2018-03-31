
    {
       title: Classic Diplomacy
       width: 1000
       height: 1000
       players: [england, france, ...]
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
             borderCoords: [x1,y1, x2,y2, x3,y3, ...]
             coasts: [
                {
                   name: Coast
                   path: [x1,y1, x2,y2, x3,y3, ...]
                   spawnCoord: [x, y]
                }
             ]
             canalCoords: [x1,y1, x2,y2, x3,y3, ...]
             supplyCoord: [x, y]
             spawnCoord: [x, y]
             labelCoord: [x, y]
          }
       ]
    }
