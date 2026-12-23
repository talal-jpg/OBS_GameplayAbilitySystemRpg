↑ [[Notes from Claude v2]]

# v2 Words to Know

Every technical word the v2 notes use, in plain language. The other pages link here, so you can hover or click a word you do not know and come back.

## Mind map

```mermaid
mindmap
  root((Words))
    Engine
      Actor and component
      Subsystem
      Spline
    Multiplayer
      Server and client
      Replication
      RPC
      Prediction
    Abilities
      ASC
      Ability
      Effect
      Attribute
      Owner and avatar
    World
      PCG
      Instanced mesh
      Nanite
      Geometry Collection
      Niagara
    Characters
      Control Rig
      Physics Asset
      Mass
    Working with Claude
      Thread
      Pull request
      PIE and harness
```

## The engine

### Actor and component
An **actor** is anything that can stand in the level: a platform, a ship, the mech. A **component** is a part bolted onto an actor: a mesh, a sound, a movement brain. `AMyHexPlatform` is an actor; the hundreds of tiles it shows live in one mesh component on it.

### Blueprint and C++ class
A **C++ class** holds the logic and the default numbers. A **Blueprint** is a child of it made in the editor, where the meshes, materials and tuned numbers are filled in. `BP_MyHexPlatform` is the Blueprint child of the C++ class `AMyHexPlatform`. A number changed in the Blueprint wins over the C++ default.

### Subsystem
A manager object the engine creates by itself, one per world (or per game). Nobody places it in the level. `UMyHexBridgeSubsystem` is the one manager that plans all the bridges.

### Data asset
A file that holds only settings, no logic. For example the look of the swarm (`MechVisual`) is a data asset.

### Socket
A named point on a mesh or skeleton where something can be attached, for example `Cannon_Muzzle_L` on the airship.

### Spline
A smooth curve through a few points. The endless path is one long spline, and every bridge follows a small one.

### Trace
An invisible line (or ball) the game shoots through the world to ask "what is there?". The grapple uses traces to find something to hold.

### Tick
Code that runs every frame. Fewer things that tick means a faster game, so much of this project uses slower timers instead.

## Multiplayer

### Server, client and host
The **server** is the one copy of the game that decides what is true. A **client** is another player's copy that shows it. In this game the **host** is a player whose game is the server as well (a "listen server").

### Authority
"Has authority" means "this copy is allowed to decide". For almost everything here that is the server.

### Replication
The server sending a value to the clients whenever it changes. "Replicated" on a variable means the clients get it by themselves. "Initial only" means it is sent once, when the actor first appears.

### RPC
A function call sent over the network. A **Server RPC** goes from a client to the server ("I pressed fire"), a **Client RPC** goes to one player, and a **Multicast** goes to everybody.

### Prediction
Your own machine does the move at once and the server confirms it a moment later, so you never feel the delay. If the server disagrees, your machine corrects itself.

### Relevant and dormant
The server only sends an actor to a client while it is **relevant** (near enough, or marked always relevant). A **dormant** actor is one the server stops checking, because nothing on it changes. That saves a lot of work.

### Possess
A controller (the player) taking control of a pawn (a body). On this project the player possesses the mech, and the ship while flying it.

### Travel
Moving every player to another map, or restarting the same map, without closing the game.

## Abilities

### GAS
The **Gameplay Ability System**, Unreal's own system for abilities, health, damage, cooldowns and buffs. Damage, stun, burn and the gun shot all go through it here.

### ASC
The **Ability System Component**: the box on an actor that holds its abilities, its numbers and its active effects. No ASC means the actor cannot use abilities or take GAS damage.

### Ability
One thing a character can do: shoot, beam, double jump. Class names start with `GA_`. An ability must be **given** (granted) to an ASC before it can be used.

### Attribute and attribute set
An **attribute** is a number GAS looks after, such as Health or Mana. An **attribute set** is the group of attributes an actor owns.

### Effect
A **gameplay effect** (`GE_`) changes attributes or adds tags: damage, burn, stun, a cooldown. It can be instant, last a while, or last until removed.

### Gameplay cue
The visuals and sounds that belong to an effect, such as sparks on a hit. A cue never changes the game itself.

### Gameplay tag
A label like `Debuff.Stun`. Code asks "does this actor have the tag?" instead of keeping its own true/false variables.

### Owner and avatar
Every ASC has two actors. The **owner** is where the ASC really lives; the **avatar** is the body that acts in the world. For the player the owner is the PlayerState and the avatar is the mech, so health and abilities survive a respawn. For the ship and the Burrower both are the actor itself.

### Init ability actor info
The call `InitAbilityActorInfo(owner, avatar)` that tells an ASC who those two are. It has to run on the server and on the client, or abilities do nothing there.

## Building the world

### PCG
**Procedural Content Generation**, Unreal's node graphs that place things by rule instead of by hand. The platforms, the bridge parts, the props and the fog are all placed by PCG graphs.

### Seed
A number that decides every random choice. The same seed gives the same result on every machine, so the server does not have to send it all.

### Instanced mesh
Hundreds of copies of one mesh drawn in one go (`ISM`). All tiles of a platform are one instanced mesh, which is why a platform is cheap to draw.

### Nanite
Unreal's way to draw very detailed meshes by loading only the triangles you can see. The number of triangles then matters much less.

### LOD
**Level of detail**: simpler versions of a mesh for when it is far away.

### Geometry Collection
A mesh cut into pieces beforehand, so Unreal's physics (Chaos) can break it. Falling hex pillars are Geometry Collections.

### Niagara
Unreal's particle system: beams, sparks, smoke, fog, embers.

### RVT
**Runtime Virtual Texture**: the ground's colour is painted into a big texture that other meshes read, so grass and stones blend into the tile under them.

### Material instance
A copy of a material with its own numbers (colour, strength) that is quick to change.

## Characters

### Skeletal mesh
A mesh with bones, so it can move. The mech, the Burrower and the ship are skeletal meshes. A sentinel is not: it is one copy in an [[#Instanced mesh|instanced mesh]].

### Animation Blueprint
Decides which animation plays on a skeletal mesh and mixes them (`ABP_`). The C++ part behind it is the **anim instance**.

### Montage
A one-off animation started from code, such as a shot or a hit reaction.

### Control Rig
A small program that moves bones by calculation instead of by a recorded animation: legs find the ground, cannons aim, cables hang.

### Physics Asset
The list of simple shapes (**bodies**) and joints that stand in for a skeletal mesh in physics. It is what bullets hit and what falls over in a ragdoll.

### Ragdoll
Letting physics take over a body, so it falls limp.

### Mass
Unreal's system for very many simple things at once. The sentinel swarm uses it: a sentinel is a row of data (an **entity**, made of small pieces called **fragments**), never an actor. Small programs called **processors** go over all rows every frame.

## Working with Claude

### Thread
One conversation with Claude about one job, such as "Fix grapple angle and swing bugs". Threads work side by side in the same project. [[v2 Threads]] lists all of them.

### Commit, branch and merge
A **commit** is one saved step in git. A **branch** is a separate line of commits. `redo3` is the project's main branch; **merging** a branch copies its commits into `redo3`.

### Pull request
A branch offered for merging, with a number, a description and a list of changes ("PR 20"). A **draft** pull request is one that is not ready yet. Open means not merged: your game does not have it until it is merged and pulled.

### Git LFS
**Large File Storage**. Big binary files (meshes, Blueprints, textures) are stored apart from the code. `git lfs pull` downloads them.

### Unity build
Unreal compiles many C++ files glued together. Two files that each have a helper with the same name then clash, which is why some names have odd prefixes.

### PIE and Standalone
**Play In Editor** runs the game inside the editor. **Standalone** runs it as its own window, which gives truer speed numbers.

### Harness
A small test script that starts a play session by itself, does things (joins two players, fires, flies the ship) and writes down what happened. Harnesses here run on their own copy of the project.

### Console command
Text you type after pressing the \` key, such as `stat fps`. Names with dots, such as `mech.Swarm.NetPositionTolerance`, are **console variables**: settings you can change while the game runs.

---
[[Notes from Claude v2]] · next: [[v2 History]] →
