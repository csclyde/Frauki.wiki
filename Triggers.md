## Description

Triggers exist on their own object layer in the map, one per slice. They are represented by rectangle objects in Tiled. They have a default set of properties listed below. When the game starts, a trigger manager will parse these layers and create the triggers. Then, every frame the trigger manager will determine which triggers are near the camera, and activate that trigger. Active triggers have their execution condition checked first. It can either fire only when the player first enters it, fire while they stay within in, or once they leave it. Then, it checks that the condition is true. If it is, it performs the specified action. The "Once" property will determine whether the trigger can only fire once, or if it can fire any number of times. if it fires once, its activation will also disable it.

Conditions are just javascript functions that return true or false. If no condition is specified, it will just activate based on what the execute parameter states. The condition value can be the name of a function, and then a comma separated list of parameters. For instance, Condition: PlayerEnergyBetween,0,10 will call the function PlayerEnergyBetween, and pass 0 and 10 to it. 

Actions are arrays of events + parameters. When they are activated, the list will be parsed sequentially and the events sent out. For instance:

    playCutscene: [
        { event_name: 'remove_control' },
        { event_name: 'wait', params: { duration: 2000 } },
        { event_name: 'player_jump', params: { jump: true } },
        { event_name: 'return_control' }
    ]

## Code
In the code, there should be a trigger class. One of these will be instantiated for each trigger defined in the map. The trigger class has an internal timer that is set by the "wait" command. So the wait command will only pause that individual trigger. The class also accepts the list of actions, and will sequentially call the events.

There is also a trigger manager. This will hold a list of all the triggers and determine which are activate (within the camera radius). Then, it will check if the execute conditions on each have been triggered. 

## Trigger properties
- Execute: enter, stay, exit
- Once: true, false
- Condition: condition_name
- Action: action_name

## Trigger events
- set_flag: name, value
- wait: duration
- spawn_enemy: type, position

## Remaining Questions
How will other objects/tiles be specified? There should be a generic mechanism for a trigger to reference other objects, so that it may act on them. This could be individual names of objects, or it could be other "regions", where the trigger will reference all objects within the region. The region itself is just a rectangle. Every trigger itself could be a region.