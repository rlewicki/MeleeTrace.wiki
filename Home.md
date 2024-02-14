# Quick Start
## Melee Trace Component
The heart of the plugin is the `UMeleeTraceComponent` actor component. This component should be attached to an actor that will be the owner of the traces. In most cases this will be a character.

Example character actor's hierarchy:

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/10b1a642-b086-41a9-9788-5531fc7938b0)

### Properties
The component itself has only one property which is the trace channel used for tracing hits. Please note that the default value for this property is assigned from [Project Settings](https://github.com/rlewicki/MeleeTrace/wiki#project-settings) but be overriden per component here.

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/ea752170-402b-4577-8a02-1754e8429ab4)

### API
`Start Trace`

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/91a21f40-33a2-4721-8594-eaf0184c9e5c)

`End Trace`

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/0dc8be19-fc97-40a0-8ba9-10c1405fb655)

`Start Trace With Context`

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/9993058e-f332-41ab-8d63-39fd8f7831f1)

`End Trace With Context`

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/9e5ed967-531f-4c1e-ac80-36b55357a4ec)

`Force End All Traces`

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/ebc0e91e-70a5-47da-8f30-f2f6d64f02ef)

`Is Any Trace Active`

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/6c65dfa2-a599-4b5b-96c1-551b7223388d)

`Set Trace Channel`

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/e3f51434-822a-46b1-a87b-8f80d53e75f0)

`Get Trace Channel`

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/5626b21a-089a-4a02-9b34-c63a019b88ba)

`Get Actors Hit By Trace`

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/9b9f6b69-2df5-49fc-a861-9af29a33b069)

`Get Actors Hit By Trace With Context`

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/113eb674-727b-48dc-88f9-6a23dfd156f6)

`Invalidate Melee Trace Handle`

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/95cb2f3f-e48b-471b-8571-b65b2f277a4e)

`Is Melee Trace Handle Valid`

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/04c1909f-beb8-4afa-800c-f0d354b7f79d)

### Other

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/ddeff06a-3e30-4a67-b4ce-4760add0d4c2)

Notice that the structure has object instance property which can be one of the following:

`Make Line Shape`

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/36e4710e-9664-46cc-b5fb-ce5c1e443fde)

`Make Sphere Shape`

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/8f1fbd7a-2801-48e7-91bc-a1442ba533cc)

`Make Capsule Shape`

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/f7ba36f2-8e80-49fb-a68b-66f2ee44c57a)

`Make Box Shape`

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/ac372083-8fb6-4005-8508-faca98f74419)

Each shape has it's own properties for user to define.


## Anim Notify State
This is where data for each individual trace is defined. First thing to do is to add a `Melee Trace` anim notify state to a `Notifies` track. Then match it's start and end position to match when you want to start tracing for hits and when you want to stop.

Example start:

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/be723679-9350-49e0-a177-432dd129030b)

Example end:

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/cf5d9e5a-11c4-4cfe-a4f4-38c07484852d)

Then inside the anim state properties specify `Start Socket Name` and `End Socket Name`. **The sockets can be either character's skeleton sockets OR sockets on a weapon skeletal or static mesh that is part of the owner's actor blueprint or is attached at runtime.** The melee trace component is scanning it's owner and all attached mesh components (both static and skeletal, using `UMeshComponent` base class) looking for one where both of the defined sockets exist.

`Radius` property defines the sphere trace radius used for tracing the hits. Default value of 1.0 results in sort of line trace.

`Trace Density` property defines how many sample points will be generated between the start socket and the end socket.

Example trace data configuration:

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/5a0e2704-ae1c-4c86-b322-802d95941b1e)

## Events
There are three delegates that are broadcasted from the `Melee Trace Component`.

`On Trace Start` is broadcasted whenever a new trace is started. Please note that single animation can have more than one trace (more than one anim notify states).

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/6a7f006b-1b5c-4399-a8a5-904ad483d917)

`On Trace End` is broadcasted whenever a trace ends. Please note that this doesn't mean attack animation is finished. There might be more traces defined further down the animation itself.

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/d3488d8f-2dc8-4b9d-981b-9c6ab27fabb6)

`On Trace Hit` is broadcasted whenever a trace hits a target. This is the best place if you would like to spawn hit effects and apply damage to hit target. Please note that single trace can hit an arbitrary actor ONCE. Each consecutive hit is ignored for this trace.

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/6ea6a1d1-7d6b-4cc3-a836-b720f0ede999)

There is also a `Wait for Melee Trace Event Hit` latent node that tightly packs all three of the above however it does expose data that is broadcasted together with `On Trace Start` and `On Trace End`.

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/01632035-aec3-4529-b759-1ad1927100e4)

## Project Settings
By default, melee traces are using `WorldStatic` collision channel. This can be changed globally in the `Project Settings` inside `Game -> Melee Trace Settings`.

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/ed30b14a-6a62-4b21-8db7-d7618dbd51eb)

# Use cases
## Slash attack
This is the case that was presented in the gallery videos and in the section above. You define start and end socket of a weapon and use single anim notify state to define beginning and the end of the trace.

## Double sword attack
This is the case where a character holds one sword in each hand. Due to the fact that the system is scanning for a first matching skeletal mesh where defined sockets exist it is important for both swords skeletal meshes to have unique set of sockets. This way we can identify left hand sword by it having sockets named `TraceStart_LeftSword` and `TraceEnd_LeftSword`, and the right hand sword by it having sockets named `TraceStart_RightSword` and `TraceEnd_RightSword`.

With the above set you can simply define two anim notify states in parallel in separate notify tracks and it will work as expected.

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/01ed1a78-748d-4423-a895-9d3cd1aa7a79)

## Stomp attack
This kind of attack is special because it's basically an instant attack that doesn't really have duration but it also has the same beginning and the end (in most cases). Luckily the system will handle this case just fine.

Add Melee Trace anim notify state to the animation and make it just one frame long. In the properties of the state define `Start Socket Name` and `End Socket Name` to the same value. Reduce `Trace Density` to 1. Inrease `Radius` to match the stomp/explosion radius. That's it, the attack is ready to go.

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/3443acbb-eb24-4b47-bb67-15bcc433bb29)

![image](https://github.com/rlewicki/MeleeTrace/assets/10658394/6785d32f-ce88-4942-ada4-011cda4b021a)

# Debugging

For debugging purposes there are two console variables exposed for the user. To use console variable open a console by hitting `~` key and start typing.

`MeleeTrace.ShouldDrawDebug <value>` - default value set to 0. Change to `1` or `true` to see debug drawings of the traces.

`MeleeTrace.DrawDebugDuration <duration>` - default value set to 1.0. Change to arbitrary positive value to make debug drawings visible for a shorter or longer period of time.
