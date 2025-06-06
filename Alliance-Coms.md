Raw memory segments for Comms

DONT USE Raw memory segment 95

Communications idea

```Player
Developing =[]
Under attack =[]
Military suport req =[]
Military Target=[]
energy required=[]
Resource required=[]
AvoidRooms =[]
Game.time

example: 
const strategicRoomData.player = {
    Developing: {
        W8N3: 6,
        E5S7: 4,
        N2E1: 7
    },
    UnderAttack: {
        W1N2: 8,
        E3S5: 5
    },
    MilitarySupportRequired: {
        W1N2: 7,
        N7E4: 5
    },
    MilitaryTarget: {
        W4N6: 6,
        E2S8: 3
    },
    EnergyRequired: {
        W8N3: 5,
        E5S7: 6,
        N2E1: 4
    },
    ResourceRequired: {
        W4N6: 6,
        E2S8: 3
    },
    AvoidRooms: {
        W4N1: 6,
        E2S4: 3
    },
    GameTime: Game.time
};

console.log(JSON.stringify(strategicRoomData, null, 2));```