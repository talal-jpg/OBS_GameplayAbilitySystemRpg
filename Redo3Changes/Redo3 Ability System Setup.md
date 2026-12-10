↑ [[Redo3 Changes Index]]

# Ability System Setup

AuraRedo3 · redo3 at `9085161` · every actor that has an ability system, as of 2026-11-29

This page puts the Gameplay Ability System (GAS) setup of every actor in the game side by side: the player mech, the older enemies, the Burrower, the airship, its machine-gun turrets and the Mech Sentinels. For each one it answers the same questions: which class it is built on, where its ability system component (ASC) and attribute set live, who is the owner and who is the avatar, when `InitAbilityActorInfo` runs, when it gets abilities, how its starting attributes are set, which level it has, and what happens when it is damaged, dies or is killed for XP. Talal asked for this on 2026-12-10, "specially the burrower and ship".

The short answer for those two. **The Burrower** is an enemy character like the others: `ABurrowerCharacter` derives from `AMyEnemyChar`, which creates its `UMyAbilitySystemComponent` and `UMyAttributeSet` in its constructor. `AMyEnemyChar::BeginPlay` runs `InitAbilityActorInfo(this, this)` on every machine, the Burrower gets no abilities at all (its startup list is empty), and its own C++ applies the Primary, Secondary and Vital attribute effects on the server right after, at its `CharacterLevel` (1, or 1 to 4 from the match difficulty). **The airship** is a pawn, not a character: `AAirshipPawn` derives from `APawn` and creates its own `UMyAbilitySystemComponent` and `UMyAttributeSet`. It runs `InitAbilityActorInfo(this, this)` in its `BeginPlay` on every machine, refreshes the actor info whenever a controller possesses or leaves it, never gets an ability, and has its `MaxHealth` (2000), `Health` and `Armor` set directly on the server, with no gameplay effects. The player who flies it keeps their own ASC on their PlayerState the whole time, with their mech as its avatar.

One rule ties it together: everything that can be hurt carries a `UMyAttributeSet`, because every damage source in the game writes `UMyAttributeSet::IncomingDamage`, and only `UMyAttributeSet::PostGameplayEffectExecute` turns that into health loss, death, XP and damage numbers. Only the sentinels differ: they share one server-side proxy instead of an ASC each.

Sources: the C++ on redo3 at `9085161` (PR #25, 2026-11-29 15:55), and the two GAS research notes the threads wrote before building on the project's GAS code, `Docs/Burrower/gas_patterns.md` (Burrower thread, 2026-11-21) and section 1 of `Docs/Airship/research_cpp.md` (airship thread, 2026-11-22). What Blueprints and `.uasset` effects contain (the mech's ability lists, the attribute effects' values) is binary; it comes from those notes where they decoded it. Engine behaviour (what `InitializeComponent` does, which calls GAS refuses on a client) is as `research_cpp.md` cites it from the 5.8 engine source.

> [!note] Words used on this page
> - **ASC**: the ability system component, `UAbilitySystemComponent`. Here it is always the project's `UMyAbilitySystemComponent`, except on the sentinels' proxy. It holds the granted abilities, the active effects, the tags and the attribute sets.
> - **Attribute set**: `UMyAttributeSet`: Health, Mana, Armor and the other numbers, plus the meta attributes `IncomingDamage` and `IncomingXP`.
> - **Owner and avatar**: the owner actor holds the ASC; the avatar is the actor that acts and gets hit in the world. For the player they differ (the PlayerState and the mech). For everything else both are the actor itself.
> - **Actor info**: the ASC's `FGameplayAbilityActorInfo`: owner, avatar, player controller, mesh, movement component. `InitAbilityActorInfo(Owner, Avatar)` sets it, and `RefreshAbilityActorInfo()` reads it again for the same owner and avatar.
> - **Mixed replication**: the mode `UMyAbilitySystemComponent` sets. The owning client gets every active effect; other clients get only tags and cues. Attribute values replicate to every client either way.

## Mind map

```mermaid
mindmap
  root((Ability system setup))
    Shared pieces
      UMyAbilitySystemComponent
      UMyAttributeSet
      UExecCalc_Damage
      SetByCaller damage effects
      IMyCombatInterface
      PostGameplayEffectExecute
    Player mech
      ASC on AMyPlayerState
      Avatar is the current pawn
      PossessedBy and OnRep_PlayerState
      bAbilitiesGiven
      First spawn or respawn path
    Enemies
      AMyEnemyChar
      BeginPlay on every machine
      Attributes from the Blueprint
    Burrower
      Built on AMyEnemyChar
      No abilities
      InitializeBurrowerAttributes
      Level from the match difficulty
      Warrior XP reward
    Airship
      APawn with its own ASC
      BeginPlay on every machine
      Refresh on possession
      Attributes set directly
      No abilities
    Pilot while flying
      ASC stays on the PlayerState
      Abilities cancelled at boarding
      Crew share
      Vitals kept at exit
      No XP
    Turrets
      AActor with its own ASC
      400 health
      Ship ASC fires the rounds
    Sentinels
      One GAS proxy per world
      Server only
      UMechSentinelAttributeSet
```

## At a glance

### Classes

```mermaid
classDiagram
  AActor <|-- APawn
  AActor <|-- APlayerState
  APawn <|-- ACharacter
  ACharacter <|-- AMyCharBase
  AMyCharBase <|-- AMyCharPlayer
  AMyCharBase <|-- AMyEnemyChar
  AMyEnemyChar <|-- ABurrowerCharacter
  APawn <|-- AAirshipPawn
  AActor <|-- AAirshipTurret
  AActor <|-- AMechSentinelGASProxy
  APlayerState <|-- AMyPlayerState
  AMyPlayerState --> AMyCharPlayer : ASC avatar
  AAirshipPawn --> AAirshipTurret : spawns two
  class AMyCharBase {
    <<Abstract>>
    MyAbilitySystemComponent
    MyAttributeSet
    StartupAbilities
    PassiveStartupAbilities
    GiveStartupAbilities()
    GivePassiveStartupAbilities()
  }
  class AMyPlayerState {
    creates the ASC and UMyAttributeSet
    Level
  }
  class AMyCharPlayer {
    PossessedBy()
    OnRep_PlayerState()
    InitAbilitySystemAfterRespawn()
  }
  class AMyEnemyChar {
    creates the ASC and UMyAttributeSet
    CharacterLevel
    BeginPlay()
  }
  class ABurrowerCharacter {
    CharacterClass Warrior
    InitializeBurrowerAttributes()
  }
  class AAirshipPawn {
    creates the ASC and UMyAttributeSet
    MaxHealth 2000
    ShipLevel 1
    NotifyControllerChanged()
  }
  class AAirshipTurret {
    creates the ASC and UMyAttributeSet
    TurretMaxHealth 400
  }
  class AMechSentinelGASProxy {
    plain ASC not replicated
    UMechSentinelAttributeSet
  }
```

`AMyCharBase` (`UCLASS(Abstract)`) implements `IAbilitySystemInterface` and `IMyCombatInterface` for both characters; it only holds pointers to an ASC and a set, and each subclass decides where they come from. `AAirshipPawn` and `AAirshipTurret` implement both interfaces themselves. `AMyPlayerState` holds the player's ASC but does not implement `IAbilitySystemInterface`; lookups go through the pawn, and `GetAbilitySystemComponentFromActor` on the PlayerState still finds it by a component search.

### Who owns the ability system

| Actor | Built on | ASC and attribute set | Owner / avatar | Replication |
|---|---|---|---|---|
| Player mech (`BP_MyCharMech`) | `ACharacter` > `AMyCharBase` > `AMyCharPlayer` | `UMyAbilitySystemComponent` "MyAbilitySystemComponent" and `UMyAttributeSet` "MyAttributeSet", made by `AMyPlayerState`'s constructor; the pawn copies the pointers at each possession | the PlayerState / the mech it currently possesses | replicated, Mixed |
| Older enemies (Blueprints of `AMyEnemyChar`) | `ACharacter` > `AMyCharBase` > `AMyEnemyChar` | "AbilitySystemComponent" and "AttributeSet", made by `AMyEnemyChar`'s constructor | itself / itself | replicated, Mixed |
| Burrower (`BP_Burrower`) | `AMyEnemyChar` > `ABurrowerCharacter` | inherited from `AMyEnemyChar`, no set of its own | itself / itself | replicated, Mixed |
| Airship (`BP_AirshipPawn`) | `APawn` > `AAirshipPawn` | "AbilitySystemComponent" and "AttributeSet", made by `AAirshipPawn`'s constructor | itself / itself | replicated, Mixed |
| Machine-gun turret (`BP_AirshipTurret`) | `AActor` > `AAirshipTurret` | "AbilitySystemComponent" and "AttributeSet", made by `AAirshipTurret`'s constructor | itself / itself | replicated, Mixed |
| Mech Sentinels | `AActor` > `AMechSentinelGASProxy`, one per world | a plain `UAbilitySystemComponent`, `UMechSentinelAttributeSet` and a `UMyAttributeSet` "SourceAttributeSet" | the proxy / the proxy | not replicated, server only |
| Cannonball | `AActor` > `AAirshipCannonball` | none: its health is a plain float | | |

### When it is set up

| Actor | `InitAbilityActorInfo` | Abilities | Starting attributes | Level |
|---|---|---|---|---|
| Player mech | `(PlayerState, pawn)` in `PossessedBy` (server) and `OnRep_PlayerState` (clients), at every possession | first pawn only, on the server: `StartupAbilities` (equipped, with their input tags) and `PassiveStartupAbilities` (activated once); later level-up abilities as Eligible | first pawn: Primary, Secondary and Vital effects; every later pawn: Vital again | `AMyPlayerState::Level`, replicated, starts at 1 |
| Older enemies | `(this, this)` in `AMyEnemyChar::BeginPlay`, every machine | their `StartupAbilities`, in `BeginPlay` | the Blueprint calls `UMyBPFuncLib::InitializeEnemyAttributes` | `CharacterLevel`, set on the Blueprint |
| Burrower | the same, inherited | none: the list is empty | `InitializeBurrowerAttributes`, C++, server, right after `Super::BeginPlay` | `CharacterLevel` 1, or the match difficulty's 1 to 4 |
| Airship | `(this, this)` in `AAirshipPawn::BeginPlay`, every machine; `RefreshAbilityActorInfo` at every change of controller | none | server sets base values: `MaxHealth` 2000, `Health` = `MaxHealth`, `Armor` 0 | `ShipLevel` 1, used only for the specs it sends |
| Turret | `(this, this)` in `AAirshipTurret::BeginPlay`, every machine | none | server sets base values: `MaxHealth` and `Health` 400, `Armor` 0 | its ship's level |
| Sentinel proxy | `(this, this)` in `PostInitializeComponents`, server | none | each sentinel's values are loaded from its Mass fragment for every hit | |

Before any of these calls, the engine has already done one: `UAbilitySystemComponent::InitializeComponent` runs `InitAbilityActorInfo(Owner, Owner)` and collects every `UAttributeSet` outered to the owner actor, which is how each constructor-made set gets registered with no code. So until the player's first possession, the PlayerState is its own ASC's avatar.

## How it works

```mermaid
flowchart TD
  CTOR["Constructor: CreateDefaultSubobject makes the ASC and its attribute set"] --> INITC["ASC InitializeComponent: InitAbilityActorInfo(owner, owner), registers the set"]
  INITC --> WHO{"Which actor?"}
  WHO -- "player mech" --> PLAYER["PossessedBy (server), OnRep_PlayerState (client): InitAbilityActorInfo(PlayerState, pawn)"]
  WHO -- "enemy, Burrower" --> ENEMY["AMyEnemyChar::BeginPlay, every machine: InitAbilityActorInfo(this, this), GiveStartupAbilities"]
  WHO -- "airship, turret" --> SHIP["BeginPlay, every machine: InitAbilityActorInfo(this, this)"]
  WHO -- "sentinel proxy" --> PROXY["PostInitializeComponents, server: InitAbilityActorInfo(this, this)"]
  PLAYER --> FIRST{"bAbilitiesGiven set?"}
  FIRST -- "no: first pawn" --> PGIVE["Primary, Secondary, Vital effects, startup and passive abilities"]
  FIRST -- "yes: respawn, or back from the helm" --> PRESP["State.Dead to 0, Vital effect again"]
  ENEMY --> EATTR["Server: InitializeEnemyAttributes from the Blueprint, or the Burrower's InitializeBurrowerAttributes"]
  SHIP --> SATTR["Server: MaxHealth, Health and Armor as base values, no effects, no abilities"]
  SHIP --> SPOSS["Airship: RefreshAbilityActorInfo when a controller possesses or leaves it"]
  PROXY --> SENT["Per hit: loads the sentinel's attributes, ExecCalc_SentinelDamage"]
  PGIVE --> DMG["Damage: a spec with SetByCaller SetDamageByCaller writes IncomingDamage"]
  PRESP --> DMG
  EATTR --> DMG
  SATTR --> DMG
  DMG --> POST["UMyAttributeSet::PostGameplayEffectExecute (server): gates, Health, Die, XP, hit react, damage number"]
```

1. **Construction.** Each actor that owns an ASC makes it and its `UMyAttributeSet` as default subobjects. `UMyAbilitySystemComponent`'s constructor sets `SetIsReplicated(true)` and the Mixed replication mode, so every one of them replicates. The ASC's `InitializeComponent` registers the set and gives it a first actor info of (owner, owner).
2. **Actor info.** The player's ASC is pointed at the pawn when the controller possesses it, on the server in `AMyCharPlayer::PossessedBy` and on clients in `OnRep_PlayerState`, and again for every new pawn. Everything else calls `InitAbilityActorInfo(this, this)` itself: the enemies and the Burrower in `AMyEnemyChar::BeginPlay`, the airship and the turrets in their `BeginPlay`, all on every machine. Only the airship changes controllers, so only it calls `RefreshAbilityActorInfo` later.
3. **Abilities.** Only characters get abilities. The player's are given once per PlayerState, by the first pawn, on the server. The older enemies give theirs in `BeginPlay`. The Burrower's list is empty, and the airship, the turrets and the sentinel proxy never get any.
4. **Starting attributes.** Characters get them from gameplay effects (Primary, then Secondary, then Vital), the player at the PlayerState's level and enemies at `CharacterLevel`. The airship and the turrets just set base values on the server. The order matters everywhere: `UMyAttributeSet::PreAttributeChange` clamps `Health` to `MaxHealth`, so `MaxHealth` has to exist before `Health` is filled.
5. **Damage.** Every damage source makes a spec with SetByCaller `SetDamageByCaller` that ends in `IncomingDamage` on the target's `UMyAttributeSet`. The server's `PostGameplayEffectExecute` applies the gates, takes it off `Health` and calls `IMyCombatInterface::Die` on a fatal hit ([[#Damage, death and XP]]).

## Shared pieces

**`UMyAbilitySystemComponent`** (`AbilitySystem/MyAbilitySystemComponent`):

- Constructor: `SetIsReplicated(true)`, `ReplicationMode = Mixed`.
- `bAbilitiesGiven` is a plain bool, not replicated. `AMyCharPlayer::GiveStartupAbilities` sets it on each machine that runs it and broadcasts `OnAbilitiesGivenDelegate`, which the overlay's widget controller listens to. The respawn check reads it, and `AbilityInputPressed` returns at once while it is false.
- Ability input matches by tag: `AMyCharBase::GiveStartupAbilities` adds the ability's `InputTag`, its `AbilityTag` and `Ability.Status.Equiped` to each spec's dynamic source tags, and `AMyPlayerController2`'s pressed, held and released handlers call `AbilityInputPressed`, `AbilityInputHeld` and `AbilityInputReleased` on the PlayerState's ASC with the key's tag. Null entries in the list are skipped since `9dd0d5d`.

**`UMyAttributeSet`** (`AbilitySystem/MyAttributeSet`):

- Vital: `Health`, `MaxHealth`, `Mana`, `MaxMana`. Primary: `Strength`, `Agility`, `Intelligence`. Secondary: `HealthRegen`, `ManaRegen`, `MagicResist`, `Armor`, `AttackSpeed`, `MoveSpeed`, `TurnSpeed`, `AttackDamage`, `CritChance`. Meta: `IncomingDamage`, `IncomingXP`.
- `PreAttributeChange` clamps `Health` to [0, `MaxHealth`], and `PostGameplayEffectExecute` clamps `Health` and `Mana` again after each effect.
- `MoveSpeed` is declared `ReplicatedUsing` but is missing from `GetLifetimeReplicatedProps`, so it never reaches clients (since `bd62bc6`, before this run). No C++ reads it.

**`UExecCalc_Damage`** captures the target's `Armor` and `IncomingDamage` and the source's `CritChance`, reads the SetByCaller value and writes it to `IncomingDamage` as an Override. Block (`Armor` percent) and crit (`CritChance` percent) are random rolls that only colour the damage number: the scaling is commented out. Effects that use it, such as `GE_ProjectileDamage`, need a `UMyAttributeSet` on the source too, or the crit chance reads 0.

**Damage effects.** All of them put a SetByCaller `SetDamageByCaller` magnitude into `IncomingDamage`: the Blueprint effects of the abilities (`GE_GunShootDamage`, `GE_BeamDamage`, `GE_ProjectileDamage`), `UMySetByCallerDamageEffect` for the beam splash ([[Redo3 Beam Splash]]), `GE_SentinelAttack` for sentinel bullets ([[Redo3 Mech Sentinel Updates]]), and `UAirshipDamageEffect` for the airship's cannonballs, hull impacts, turret rounds and crew share (instant, one Additive modifier; [[Redo3 Airship Turrets and Crew#Crew damage]]).

**`IMyCombatInterface`**: `Die`, `IsDead`, `GetLevel`, `GetOnDeathDelegate`, `GetCombatSocketLocation`. `UMyAttributeSet` finds `Die` with a native cast, so an actor must inherit the interface in C++. `AMyCharBase`, `AAirshipPawn` and `AAirshipTurret` do.

## The player mech

`BP_MyCharMech` is `ACharacter` > `AMyCharBase` > `AMyCharPlayer` (plus `IMyPlayerInterface`, for XP and level). Its ASC and `UMyAttributeSet` live on `AMyPlayerState`, so XP, level, spent points, granted abilities and their effects survive death, respawn and piloting. The pawn's `MyAbilitySystemComponent` and `MyAttributeSet` are pointers it copies from the PlayerState, and its `GetAbilitySystemComponent()` returns that pointer. This matches Talal's own note [[PlayerState]]: construct them in the PlayerState, initialise them in the character's possession for the server and in `OnRep_PlayerState` for clients.

```mermaid
sequenceDiagram
  participant GM as AMyGameMode (server)
  participant PC as Player controller
  participant P as Mech pawn
  participant ASC as PlayerState ASC
  participant CL as Clients
  GM->>PC: spawn a pawn and possess it
  PC->>P: PossessedBy
  P->>ASC: InitAbilityActorInfo(PlayerState, pawn)
  alt bAbilitiesGiven is false (first pawn)
    P->>ASC: InitializeAttributes: Primary, Secondary, Vital at the player level
    P->>ASC: GiveStartupAbilities, then bAbilitiesGiven = true
    P->>ASC: GivePassiveStartupAbilities (activate once)
  else respawn, or back from the airship
    P->>ASC: InitAbilitySystemAfterRespawn: State.Dead to 0, Vital again
  end
  P->>P: RegisterToBoostingState, anim instance InitializeASC, HUD InitOverlay
  ASC-->>CL: abilities, effects and attributes replicate
  CL->>P: OnRep_PlayerState runs the same steps
  Note over CL,P: GAS refuses the gives and effects on a client, but the actor info and the local flag are set
```

1. **Server, `PossessedBy`.** It reads `bAbilitiesGiven` from the PlayerState's ASC first, then calls `InitAbilityActorInfo(PlayerState, this)` and copies the two pointers.
   - **First pawn** (`bAbilitiesGiven` false): `InitializeAttributes` applies `PrimaryAttributesEffect`, `SecondaryAttributesEffect` and `VitalAttributesEffect` at `GetLevel()` (the PlayerState's `Level`) with the pawn as the context's instigator. On `BP_MyCharMech` they are `BP_PrimaryAttributesEffect`, `BP_SecondaryAttributesEffect` and `BP_VitalAttributesEffect` (decoded in `research_cpp.md`). Then `GiveStartupAbilities` gives each `StartupAbilities` class (equipped, with its input and ability tags), sets `bAbilitiesGiven` and broadcasts. Then `GivePassiveStartupAbilities` gives and activates each passive once (`GiveAbilityAndActivateOnce`); `GA_ListenForAttribEvents`, which turns XP events into `IncomingXP`, is one of them on `BP_MyCharMech` since PR #11.
   - **Any later pawn** (`bAbilitiesGiven` true): `InitAbilitySystemAfterRespawn` sets the loose `State.Dead` count to 0 and, on the server, applies only the Vital effect again to refill Health and Mana. Primary would undo spent attribute points and the infinite Secondary would stack, and both are still on the ASC.
   - Then, either way, `RegisterToBoostingState`, `UMyAnimInstance::InitializeASC` and, for a local player controller, `AMyHUD::InitOverlay` (which returns if the overlay already exists).
2. **Clients, `OnRep_PlayerState`.** The same steps when the replicated PlayerState arrives (on the owning client and on every other client, for each player's pawn). The calls that need authority do nothing there: `GiveAbility` and `GiveAbilityAndActivateOnce` log "called on the client, not allowed" and return, and the attribute effects have no prediction key and are dropped. What the client keeps is the actor info and its own `bAbilitiesGiven`, which the input check and the next respawn read. The abilities, active effects and attribute values arrive from the server. The code still carries Talal's comment "TODO check if Attributes and Abilities are only inited on the server and auto replicated to clients": they are.
3. **Level ups** give the abilities listed in the PlayerState's `MyLevelUpInfo` for the new level with `Ability.Status.Eligible` instead of Equiped (`AMyCharPlayer::LevelUp`).
4. **Death.** `AMyCharPlayer::Die` returns if `bIsDead` is set, else `MulticastHandlePlayerDeath` sets `bIsDead`, adds the loose `State.Dead` tag on every machine and broadcasts, and the mech disintegrates. 5 s later `AMyGameMode` cancels the dead pawn's active abilities (`CancelActiveAbilities`, passives keep running for the next pawn), destroys it and spawns a new one, which takes the respawn path ([[Redo3 Mech Character#Respawn]]). A kill on a player pays no XP.

**A new PlayerState starts over.** The respawn path depends on the same PlayerState. A player who joins gets a fresh one, and so does everyone after each `TravelToRound` (the seamless server travel back to the lobby or into a restart), because the engine makes new PlayerStates on a seamless travel and `AMyPlayerState::CopyProperties` copies only the team. So the next round runs the first-spawn path again, from level 1 with no XP ([[Redo3 Matches and Lobby]]).

## The older enemies

`AMyEnemyChar` (`ACharacter` > `AMyCharBase` > `AMyEnemyChar`, plus `IMyHighlightInterface`) is the project's enemy class from before this run, used by the goblin enemies such as `BP_GoblinSpear`. The Burrower is the only new enemy built on it in this run.

- **Constructor**: `UMyAbilitySystemComponent` "AbilitySystemComponent", `UMyAttributeSet` "AttributeSet" and the health bar widget component.
- **`BeginPlay`, on every machine, with no authority check**: `InitAbilityActorInfo(this, this)` and `GiveStartupAbilities()`, then the health bar widget is fetched and given the enemy as its controller with no null check, and the Health and MaxHealth change delegates feed it. On clients each startup ability logs the "not allowed" error.
- **Attributes are not set in C++.** The comment in `BeginPlay` says so ("InitAttrToBeCalledInBPCharClassToBeDifferentForEachEnemy"): each enemy Blueprint calls `UMyBPFuncLib::InitializeEnemyAttributes(CharacterClass, ASC, CharacterLevel)`. That applies the class's `PrimaryAttributesEffect` from the GameMode's `DA_MyEnemyCharacterClassInfo` (the asset `/Game/Level/GAS/Data/DA_CharClassInfo`) and the asset's shared Secondary and Vital effects, at `CharacterLevel`. It has no null checks, so it crashes on a client or under a GameMode without that asset; whether the Blueprints gate it on authority could not be read. It is BlueprintCallable but declared before `public:`, so C++ cannot call it.
- **Level and class**: `CharacterLevel` and `CharacterClass` (Elemental, Warrior or Ranger) have no initial value in C++, so a new subclass starts at Elemental, level 0 unless it sets them.
- **Death**: `AMyEnemyChar::Die` sets the life span (`LifeSpan` 5 s) and `AMyCharBase::Die` multicasts the death: ragdoll, capsule off, dissolve, `bIsDead`, `OnDeathDelegate`.

## The Burrower

`BP_Burrower` is `ACharacter` > `AMyCharBase` > `AMyEnemyChar` > `ABurrowerCharacter`. Deriving from `AMyEnemyChar` was Talal's decision (the thread's `BRIEF.md`: "This is fixed; do not derive from AMyCharBase"), and the thread changed no base class: whatever does not fit a 20 m flying worm is neutralised in the subclass ([[Redo3 Burrower#ABurrowerCharacter]]).

**What it inherits.** The ASC ("AbilitySystemComponent", a `UMyAbilitySystemComponent`, replicated, Mixed) and the `UMyAttributeSet` ("AttributeSet") come from `AMyEnemyChar`'s constructor, so the Burrower is the owner and the avatar of its own ASC. It adds no attribute set: `UExecCalc_Damage` and every damage effect write `UMyAttributeSet::IncomingDamage`, so with any other set every player ability would do nothing to it (`gas_patterns.md` section 0).

**Its own constructor values**: `CharacterClass = Warrior` (the kill reads that class's XP reward), `CharacterLevel = 1`, `LifeSpan = 10`, `bAlwaysRelevant = true`, `AutoPossessAI = PlacedInWorldOrSpawned` with a plain `AAIController`.

```mermaid
sequenceDiagram
  participant SUB as UBurrowerSpawnSubsystem (server)
  participant B as ABurrowerCharacter
  participant ASC as Its ASC and UMyAttributeSet
  participant AI as AAIController
  participant CL as Clients
  SUB->>B: SpawnActorDeferred, SetTargetPlayer
  SUB->>B: in a match, CharacterLevel = the difficulty's BurrowerLevel
  SUB->>B: FinishSpawning
  Note over B,ASC: InitializeComponent registers the set, actor info (this, this)
  B->>AI: PostInitializeComponents, AutoPossessAI spawns and possesses
  B->>B: BeginPlay: empty health bar widget class if none is set
  B->>ASC: AMyEnemyChar::BeginPlay: InitAbilityActorInfo(this, this)
  B->>ASC: GiveStartupAbilities with an empty list
  B->>ASC: server: InitializeBurrowerAttributes, Primary, Secondary, Vital at CharacterLevel
  ASC-->>CL: attribute values replicate
  CL->>B: BeginPlay on each client: InitAbilityActorInfo(this, this), health bar bound
```

1. **Spawn (server).** `UBurrowerSpawnSubsystem` spawns it deferred behind its player, sets the target, and in a team match writes the difficulty's level into `CharacterLevel` before `FinishSpawning`: Easy 1, Normal 1, Hard 2, Very Hard 3, Nightmare 4 (`UMyMatchSettings` presets, through `SetDifficultyOverride`; outside a match the override is 0 and `CharacterLevel` stays 1). The subsystem runs only on a listen server or standalone: it returns on clients and, with a warning, on a dedicated server.
2. **Components.** During `FinishSpawning` the ASC's `InitializeComponent` registers the attribute set and sets the actor info to (Burrower, Burrower).
3. **Possession.** `APawn::PostInitializeComponents` spawns the `AAIController` and possesses it, on the server, before `BeginPlay`. Nothing GAS happens there: `AMyEnemyChar` has no `PossessedBy`, and an AI controller is not a player controller, so the actor info has no player controller. The steering lives in the Burrower's own tick, not in the controller.
4. **`BeginPlay`, every machine.** If `BP_Burrower` sets no health bar widget class, it puts in an empty `UMyUserWidget` first, because the base `BeginPlay` uses the widget without a check. Then `Super::BeginPlay()`: `InitAbilityActorInfo(this, this)`, `GiveStartupAbilities()` over an empty list (so clients log no errors, and above all no `GA_HitReact`, which would play a montage and wait for an event), and the health bar bound to Health and MaxHealth.
5. **Attributes, server, right after.** `InitializeBurrowerAttributes` applies Primary, then Secondary, then Vital at `CharacterLevel`, with the Burrower as the context's instigator. Each comes from the Blueprint overrides `PrimaryAttributesEffect`, `SecondaryAttributesEffect` and `VitalAttributesEffect` (category `Burrower|GAS`), or when unset from the GameMode's `DA_CharClassInfo`: Warrior's primary effect and the shared secondary and vital ones, the same effects the other enemies get. It logs an error when the GameMode has no such data asset, or when an effect is missing ("MaxHealth stays 0"). It is a C++ copy because `InitializeEnemyAttributes` is private in C++, and `BP_Burrower` must not call that as well, or the effects stack. How much a higher level adds depends on the effects' curves, which are binary assets.
6. **Clients** get the attribute values by replication; their health bars follow through the same change delegates.
7. **Abilities: none, ever.** The Burrower deals no GAS damage to anyone either. It cuts tiles with its rotor box and collapses bridges in code, and the only effects its ASC ever applies are its own three attribute effects.
8. **Being hit.** Every player ability reaches it like any enemy (the aim traces hit its mesh, which blocks Visibility), and so does anything else that applies a damage spec to its ASC. A non-fatal hit tries `Ability.HitReact` and finds nothing; damage numbers show, because it is a character.
9. **Death and XP.** The fatal hit calls `Die`, which runs once on the server (`bBurrowerDead`, then the base life span and multicast) and ends in the Control Rig ragdoll ([[Redo3 Burrower#GAS and death]]). Then `UMyAttributeSet` looks up `XPReward` for Warrior at `CharacterLevel` (an `FScalableFloat` in `DA_CharClassInfo`, curve `CT_XPRewardForEnemy`) and sends it as the `Attribute.Meta.XP` event to the killer's avatar. A higher-level Burrower pays the curve's value for that level.

## The airship

`BP_AirshipPawn` is `APawn` > `AAirshipPawn`, which adds `IAbilitySystemInterface` and `IMyCombatInterface`. It is a physics pawn, not a character, so none of `AMyCharBase` applies: no startup ability lists, no health bar, no character death multicast. The ship implements what it needs itself, "like an enemy" in the words of `research_cpp.md`, which planned it.

**Its own ASC.** The constructor makes a `UMyAbilitySystemComponent` ("AbilitySystemComponent", replicated, Mixed) and a `UMyAttributeSet` ("AttributeSet"); the ship is owner and avatar. The plan weighed a small `UAirshipAttributeSet` (Health, MaxHealth, IncomingDamage) and rejected it: every existing damage source writes `UMyAttributeSet::IncomingDamage`, GAS drops modifiers for a set the target lacks, and the death, XP and number logic would have had to be copied (`research_cpp.md` section 1.5).

```mermaid
sequenceDiagram
  participant SHIP as AAirshipPawn
  participant ASC as Ship ASC and UMyAttributeSet
  participant PC as Pilot's controller
  participant MECH as Pilot's mech
  participant PASC as Pilot's PlayerState ASC
  SHIP->>ASC: BeginPlay, every machine: InitAbilityActorInfo(this, this)
  SHIP->>ASC: server: MaxHealth 2000, Health, Armor 0 as base values
  SHIP->>ASC: server: Health change delegate for the crew share
  SHIP->>SHIP: server: SpawnTurrets
  Note over SHIP,PASC: boarding (F at the wheel, server)
  SHIP->>PASC: CancelPilotAbilities while the mech is still the avatar
  PC->>SHIP: Possess the ship
  SHIP->>ASC: NotifyControllerChanged: RefreshAbilityActorInfo, controller is now the pilot's
  Note over SHIP,PASC: leaving (F again, server)
  SHIP->>PASC: read Health and Mana
  PC->>SHIP: Possess the mech, which first lets go of the ship
  SHIP->>ASC: UnPossessed: RefreshAbilityActorInfo, no controller
  PC->>MECH: possess the mech
  MECH->>PASC: PossessedBy: InitAbilityActorInfo(PlayerState, mech), respawn path refills
  SHIP->>PASC: write Health and Mana back
```

1. **Construction.** As above; the ASC's `InitializeComponent` registers the set.
2. **`BeginPlay`, every machine.** After the deck collision and cannon geometry, `InitAbilityActorInfo(this, this)`. Then on the server only: `SetNumericAttributeBase` for `MaxHealth` (the `MaxHealth` property, 2000) first, because `PreAttributeChange` clamps Health to it, then `Health` = `MaxHealth`, then `Armor` (0: the block chance `UExecCalc_Damage` rolls, cosmetic). Then it binds `OnShipHealthChanged` to the Health change for the crew's share, after the fill, so the fill is not counted, and spawns the turrets. No gameplay effect is applied: Strength, Mana and the rest stay 0, and nothing scales with level.
3. **No abilities.** Nothing ever gives the ship's ASC an ability. Flying, aiming and firing are the pawn's own C++ on its own input mapping (`IMC_Airship`), not abilities, and `AbilityInputPressed` would refuse anyway with `bAbilitiesGiven` false.
4. **Possession.** `PossessedBy` and `UnPossessed` lead to `NotifyControllerChanged`, on clients through `OnRep_Controller`. It updates the input mapping and the HUD and, once the actor info exists, calls `RefreshAbilityActorInfo`. The actor info takes the controller from the pawn, so it is null while nobody flies the ship and the pilot's controller while someone does (`e4c98b7`). The damage numbers of the ship's own cannon hits go to that controller. Possession also makes the pilot's controller the ship's owner, so under Mixed replication the pilot's client is the owning one.
5. **Level.** `ShipLevel` (1) is what `GetLevel` returns. It is the level of every spec the ship makes (cannonballs, turret rounds, crew share, its own damage) and the turrets' level, but it does not change the ship's health.
6. **Damage in.** Everything that hurts the ship ends in its `UMyAttributeSet::IncomingDamage`: the gun (outside a match its effect from the shooter's ASC; in a team match `ApplyShipDamage(ShipDamageGunHit, shooter)`, the ship's own effect with the shooter as the instigator), projectiles, the beam and its splash, other ships' cannonballs and turret rounds, sentinel bullets (only on a ship tagged as a bullet target), hull impacts and the console (`ApplyShipDamage` with no instigator). In a match a team ship's loose `Airship.State.SpawnProtected` tag blocks all of it, and so does the lobby ([[Redo3 Matches and Lobby]]). Every loss queues the crew's share for the next tick ([[Redo3 Airship Turrets and Crew#Crew damage]]).
7. **Death.** A fatal hit calls `AAirshipPawn::Die`, which runs once on the server: it ends spawn protection, sets the replicated `bIsDead`, multicasts the death, becomes a wreck for `WreckLifeSpan` (25 s) and ejects the crew next tick (it is called from inside the damage effect). No XP is paid, because only an `AMyEnemyChar` has a reward, and no damage number shows, as for any hit on the ship (the number code needs a character target). In a team match the ship's death costs a ship life instead.
8. **Damage out.** `MakeCannonballSpec(Instigator)` makes the spec from the ship's ASC at `ShipLevel`, with `DamageEffectClass` or the built-in `UAirshipDamageEffect`, SetByCaller `CannonballDamage`, and the context's instigator set to a gunner (`FireStation`) or to the ship (the pilot's broadside, `FireCannons`); the ship is the effect causer. Because the ship has a `UMyAttributeSet`, effects that capture the source's crit chance work.

### The pilot's own ability system

- **It never moves to the ship.** The pilot's ASC stays on their PlayerState with the mech as its avatar while they fly. Nothing calls `InitAbilityActorInfo` on it at boarding.
- **Boarding cancels abilities.** `CancelPilotAbilities` (`e4c98b7`) cancels every active ability except the passives (those given with `GiveAbilityAndActivateOnce`, which keep running), while the mech is still the avatar, because the beam, boost and hover need its controller. Mounting a gun station does the same for a gunner.
- **While flying** the mech has no controller, and its PlayerState goes with the controller's pawn, the ship. `fedfc4e` made the shared code survive that: `UAT_SendMouseCursorData` cancels instead of crashing, `IncomingXP` returns, the gun damages any actor with `UMyAttributeSet`, and the field of view tick skips the ship, which applies the setting to its own camera ([[Redo3 Mech Character#Non-character pilots]]). The ability keys are shadowed by the ship's input mapping.
- **The crew's share** of every hull loss (`CrewDamageShare` 0.25) is a spec from the ship's ASC applied to the pilot's and each gunner's PlayerState ASC. A share that would kill puts them on foot first, so the normal death and respawn run.
- **Leaving.** `UnboardPilot` reads the pilot's Health and Mana first (`bKeepVitals`, `d670ae1`). `PC->Possess(mech)` then runs `AMyCharPlayer::PossessedBy`, which sees `bAbilitiesGiven` set and takes the respawn path: `InitAbilityActorInfo(PlayerState, mech)` again and a full refill by the Vital effect. So the ship writes the Health and Mana back with `SetNumericAttributeBase` afterwards, and damage taken while flying stays. On the pilot's client `OnRep_PlayerState` takes the same respawn path. (Round 1, `e4c98b7`, saved them at boarding instead; with round 2's crew share that would have undone the damage taken while flying.)
- **No XP while flying.** A broadside names the ship as the instigator, so an enemy's XP event goes to the ship, which has no listener, and a sentinel kill pays nothing because the ship is no player avatar. Any XP event that does reach the pilot's ASC while flying is dropped by the `IncomingXP` guard (no source character, no PlayerState on the mech).
- **Gunners stay in their mech.** They are attached to the hull, not possessed out of it, so their ASC keeps working: hits with their cannon on characters, and with their turret on characters and sentinels, give them damage numbers and XP ([[#Who gets XP]]).

## The machine-gun turrets

`BP_AirshipTurret` is `AActor` > `AAirshipTurret`, with `IAbilitySystemInterface` and `IMyCombatInterface` (`d670ae1`). The ship spawns two on the server and attaches them to its hull ([[Redo3 Airship Turrets and Crew#The machine-gun turrets]]).

- **Constructor**: its own `UMyAbilitySystemComponent` and `UMyAttributeSet`; the turret is owner and avatar, so every damage source of the project can hurt it.
- **`BeginPlay`, every machine**: `InitAbilityActorInfo(this, this)`. Server: `MaxHealth`, then `Health`, both `TurretMaxHealth` (400), and `Armor` = `TurretArmor` (0) as base values. No abilities, no effects.
- **Level**: `GetLevel` returns its ship's level (1 without a ship).
- **Its rounds** are specs from the ship's ASC, not its own: `ApplyBulletDamage` sets the gunner (or the ship) as the instigator and the turret as the causer, and skips its own ship, dead targets and targets without a `UMyAttributeSet`. Sentinels in a round's path get a sentinel spec with the same instigator.
- **Hits on it** go through its own set. In a match the gun's fixed hit goes through `ApplyTurretDamage`, its own effect from its own ASC. The ship puts the spawn protection tag on its turrets' ASCs too.
- **Death**: `Die` calls `DestroyTurret` on the server: `bDestroyed` (replicated), Health 0, `OnDeathDelegate`. No XP and no damage numbers.

The **cannonballs** have no ASC. A ball is a plain actor carrying the spec its cannon made, which it applies to what it hits; its own health is a float (`BallMaxHealth`, 30 gun units) counted on the server, and sentinels in its path get a separate spec that names its ship as the instigator.

## Mech Sentinels

There is no ASC per sentinel. `AMechSentinelGASProxy` (`8dce75b`) is one hidden actor per world on the server (`bReplicates` false), spawned by `UMechSentinelSwarmSubsystem`. Its plain `UAbilitySystemComponent` is not replicated and suppresses cues; it carries `UMechSentinelAttributeSet` and a default `UMyAttributeSet` named "SourceAttributeSet", only so that effects capturing source attributes work. `PostInitializeComponents` calls `InitAbilityActorInfo(this, this)` and adds the loose tag `Unit.Sentinel`. For every hit or attack the proxy loads one sentinel's attributes from its Mass fragment (`LoadEntity`), runs the effect, and the swarm reads the result back. Damage to sentinels goes through `ExecCalc_SentinelDamage`, and a kill sends `KillXP` (10) times the wave's multiplier to the killer's avatar through `GrantKillXP`. The design is on [[MechSentinel Combat and GAS]], and what changed after PR #7 on [[Redo3 Mech Sentinel Updates]].

## Damage, death and XP

What `UMyAttributeSet::PostGameplayEffectExecute` does with `IncomingDamage`, on the server:

1. Reads it and sets it back to 0.
2. **Gates**: nothing happens when the target has the loose tag `Airship.State.SpawnProtected` (`1853bc6`, team ships and their turrets) or when `UMyTeamLibrary::IsDamageOff` says the lobby is on (`53d7a06`, unless `UMyMatchSettings::bLobbyDamage`).
3. `Health` -= damage, clamped.
4. **Fatal** (new Health 0 or less, which every later hit is too, because Health stays at 0): `IMyCombatInterface::Die()` on the target's avatar. Then only if the target is an `AMyEnemyChar`: `GetXPRewardForCharacterClass(CharacterClass, CharacterLevel)` and the `Attribute.Meta.XP` gameplay event to the source's avatar. For any other target it returns here, before the damage number.
5. **Not fatal**: `TryActivateAbilitiesByTag(Ability.HitReact)` on the target's ASC.
6. **Damage number** when the source and target characters differ: through the source's `AMyPlayerController` or `AMyPlayerController2`, whose `ShowDamageNumber_2` (Niagara) and `ShowDamageNumber` (widget) both return when the target is not a character.

The source comes from the effect context's instigator ASC: its avatar gets the XP event, and its player controller (or the avatar pawn's controller) gets the number. An ability's own context names the PlayerState as instigator (`MakeEffectContext` uses the owner and avatar), which is why a player's hits are credited to their mech.

| Target | Fatal hit | XP to the killer | Damage numbers |
|---|---|---|---|
| Player mech | `AMyCharPlayer::Die`: `State.Dead`, disintegrate, respawn after 5 s | none | non-fatal hits whose source has a player controller |
| Older enemy | `AMyEnemyChar::Die`: life span 5 s, ragdoll, dissolve | `XPReward` of its class at its level | yes |
| Burrower | `ABurrowerCharacter::Die`, once: Control Rig ragdoll, life span 10 s | Warrior's `XPReward` at its level | yes |
| Airship | `AAirshipPawn::Die`, once: wreck for 25 s, crew ejected | none (a ship life in a match) | none |
| Turret | `DestroyTurret`: a wreck | none | none |
| Sentinel | the swarm's kill flow (`SyncStateFromGAS`) | `KillXP` x the wave's multiplier | yes, through `NDC_DamageNumbers` |

### Who gets XP

An enemy character's XP event only becomes XP on an avatar that has `GA_ListenForAttribEvents` running and implements `IMyPlayerInterface`, and the `IncomingXP` step also needs the source character and its PlayerState.

| Who fired | Kill on an enemy character or the Burrower | Kill on a sentinel |
|---|---|---|
| A mech on foot (gun, beam, splash) | yes | yes |
| A gunner at a cannon | yes: the gunner is the spec's instigator | no: the ball's sentinel spec names the ship |
| A gunner at a turret | yes | yes |
| The pilot's broadside | no: the event goes to the ship | no: the ship is not a player |
| Anyone, on a player, a ship or a turret | no reward exists | |

## Gotchas

- **GAS refuses gives and effects on a client, and the code still calls them there.** `AMyCharPlayer::OnRep_PlayerState` and `AMyEnemyChar::BeginPlay` run `GiveStartupAbilities` on clients. These are the "GiveAbility called on the client, not allowed" lines in the airship and match PIE logs: each client logs them for the first pawn of every player it sees, and for every enemy with startup abilities. A respawn or a return from the helm takes the respawn path and gives nothing, so it logs nothing.
- **`bAbilitiesGiven` is per machine.** It is not replicated; each machine sets it in its own `GiveStartupAbilities`. On a client that gives nothing, it is still what lets the ability keys through `AbilityInputPressed`.
- **The respawn path keys on the PlayerState.** A new PlayerState (a new join, or every seamless travel, where only the team is copied) starts the ability system over: first-spawn effects, level 1, no XP.
- **The airship's level does not scale its health.** Its attributes are base values, not effects; change `MaxHealth` on `BP_AirshipPawn` (or `TurretMaxHealth`) instead. `ShipLevel` only goes into the specs it makes.
- **The airship's and turrets' ASCs have no abilities**, so the `Ability.HitReact` attempt on every hit finds nothing, and an XP event sent to the ship is dropped.
- **No damage numbers on ships and turrets.** `ShowDamageNumber_2` needs a character target. The other way round, the pilot sees numbers for the ship's hits on characters, and also for the crew share that lands on the crew (`SPEC_A.md`: "cosmetic, accepted"), because the ship's actor info carries the pilot's controller.
- **`State.Dead` and `Airship.State.SpawnProtected` are loose tags.** Loose tags do not replicate: `State.Dead` is added by the death multicast on every machine and cleared by `InitAbilitySystemAfterRespawn`, and spawn protection is set on the server, the only place damage is decided.
- **XP is paid again on a corpse.** Health stays 0, so every later hit is fatal again, and the XP lookup runs whether or not `Die` did anything. The Burrower's `Die` runs once and its corpse has no collision, but damage already in flight still pays. The one-line fix (an `IsDead` check before the damage block, `gas_patterns.md` 4.3) was left to Talal because it changes every enemy.
- **No enemies on a dedicated server.** `AMyEnemyChar::BeginPlay` uses the health bar widget without a check, and a dedicated server creates no widget. The Burrower spawner refuses to run there.
- **`MoveSpeed` does not replicate** (missing from `GetLifetimeReplicatedProps`), so clients must not drive anything from it.
- **`InitializeEnemyAttributes` and the XP lookup have no null checks.** A GameMode that is not an `AMyGameMode` with `DA_MyEnemyCharacterClassInfo` set crashes on an enemy's kill, and a class with no `XPReward` entry can fail its `checkf`. The Burrower's own init only logs an error, but its kill uses the same unguarded lookup.

## How it changed

All times UTC+8.

- **Before this run.** `bd62bc6` (2026-02-07 14:08) added all the attributes, with `MoveSpeed` missing from replication. `a43c50f` (2026-02-11 22:53) set up the player and enemy init, `bAbilitiesGiven` and hit react. At the baseline `fc9a077` (2026-10-03 15:46) the player's ASC was on the PlayerState and the enemies' on themselves, as above.
- **2026-11-15 14:14 `8dce75b`**: the Mech Sentinel swarm, with its server-only GAS proxy ([[Redo3 Mech Sentinel Updates]]).
- **2026-11-15 14:18 `9dd0d5d`** (the batch): `GiveStartupAbilities` skips null entries; `bIsDead` set on every machine ([[Redo3 Mech Character#Startup abilities and the death flag]]).
- **2026-11-15 14:51 `b3b02ac`** (PR #4): the respawn path. `PossessedBy` and `OnRep_PlayerState` read `bAbilitiesGiven` and call `InitAbilitySystemAfterRespawn` for every pawn after the first.
- **2026-11-21 16:45 `a414ca9`**: the Burrower on `AMyEnemyChar`, with an empty ability list and its own C++ attribute init (PR #8).
- **2026-11-22 08:27 `acc9404`** (PR #11): `GA_ListenForAttribEvents` among `BP_MyCharMech`'s passive startup abilities, so the mech takes XP at all.
- **2026-11-23 01:26 `e4c98b7` and `fedfc4e`** (PR #16): the airship pawn with its own ASC and set, `RefreshAbilityActorInfo` on every change of controller, `CancelPilotAbilities`, the pilot's vitals saved at boarding, and the guards in shared code for a pilot whose pawn is not their character.
- **2026-11-25 01:28 `d670ae1`** (PR #19): the turrets with their own ASC; the crew share as specs from the ship's ASC; gunners as instigators; the pilot's vitals read at exit instead of boarding.
- **2026-11-25 13:39 `1853bc6`** (PR #20): spawn protection in `UMyAttributeSet`, the Burrower's level from the match difficulty, and fixed gun and turret damage to team ships through the ship's and turret's own ASC.
- **2026-11-28 14:22 `53d7a06`** (PR #20): no damage in the lobby.
- **2026-12-10**: this page.

## Threads that worked on it

- [[Redo3 Threads#Model, rig and export the burrower creature|Model, rig and export the burrower creature]]: `gas_patterns.md`, the Burrower on `AMyEnemyChar` and its attribute init.
- [[Redo3 Threads#Set up Blender MCP and model airship|Set up Blender MCP and model airship]]: `research_cpp.md`, the airship's and turrets' ASCs, the pilot guards, the crew share and the match damage gates.
- [[Redo3 Threads#Respawn players ahead of leader|Respawn players ahead of leader]]: the respawn path on the PlayerState's ASC.
- [[Redo3 Threads#Death delegate compile error|Death delegate compile error]]: the null check in `GiveStartupAbilities` and `bIsDead` on every machine.
- [[Redo3 Threads#sentinel swarm waves|sentinel swarm waves]]: the sentinel GAS proxy and the mech's XP listener.
- [[Redo3 Threads#ASC tag changed delegate|ASC tag changed delegate]]: how to listen to ASC tags, no code.

## Artifacts and files

- [[Redo3 Artifact - How respawn works]]: the respawn explainer, including the `bAbilitiesGiven` check.
- In the repo: `Docs/Burrower/gas_patterns.md` (sections 0 to 5: ASC ownership, default attributes, the damage pipeline, the death flow), `Docs/Airship/research_cpp.md` section 1 (the ownership table, the damage pipeline, the set comparison), `Docs/Airship/CPP_NOTES.md` (the ship's known limits) and `Docs/Airship/round2/SPEC_A.md` (the crew share and gunner instigators).

## Where it lives

| What | Path |
|---|---|
| ASC class | `Source/Aura/Public/AbilitySystem/MyAbilitySystemComponent.h`, `Source/Aura/Private/AbilitySystem/MyAbilitySystemComponent.cpp` |
| Attribute set | `Source/Aura/Public/AbilitySystem/MyAttributeSet.h`, `Source/Aura/Private/AbilitySystem/MyAttributeSet.cpp` (`PostGameplayEffectExecute`, `SetEffectProperties`) |
| Damage calculation | `Source/Aura/Private/AbilitySystem/ExecCalcs/ExecCalc_Damage.cpp` |
| Base character | `Source/Aura/Public/Character/MyCharBase.h`, `Source/Aura/Private/Character/MyCharBase.cpp` (`GiveStartupAbilities`, `GivePassiveStartupAbilities`, `MulticastHandleDeath`) |
| Player | `Source/Aura/Private/Character/MyCharPlayer.cpp` (`PossessedBy`, `OnRep_PlayerState`, `InitializeAttributes`, `InitAbilitySystemAfterRespawn`, `LevelUp`), `Source/Aura/Private/MyPlayerState.cpp` |
| Enemies | `Source/Aura/Private/Character/MyEnemyChar.cpp`, `Source/Aura/Private/StaticLib/MyBPFuncLib.cpp` (`InitializeEnemyAttributes`, `GetXPRewardForCharacterClass`), `Source/Aura/Public/AbilitySystem/Data/DA_MyEnemyCharacterClassInfo.h` |
| Burrower | `Source/Aura/Private/Burrower/BurrowerCharacter.cpp` (`BeginPlay`, `InitializeBurrowerAttributes`, `Die`), `Source/Aura/Private/Burrower/BurrowerSpawnSubsystem.cpp` (`CharacterLevelOverride`) |
| Airship | `Source/Aura/Private/Airship/AirshipPawn.cpp` (`BeginPlay`, `NotifyControllerChanged`, `CancelPilotAbilities`, `UnboardPilot`, `MakeCannonballSpec`, `ApplyShipDamage`, `FlushCrewDamage`, `Die`), `Source/Aura/Private/Airship/AirshipDamageEffect.cpp` |
| Turret | `Source/Aura/Private/Airship/AirshipTurret.cpp` (`BeginPlay`, `ApplyBulletDamage`, `ApplyTurretDamage`, `DestroyTurret`) |
| Sentinel proxy | `Source/Aura/Private/MechSwarm/GAS/MechSentinelGASProxy.cpp`, `MechSentinelAttributeSet.cpp` |
| Data | `/Game/Level/GAS/Data/DA_CharClassInfo`, `/Game/Level/GAS/GameplayEffects/AttributeEffects/` (player effects under `Aura/`, enemy effects under `Enemy/`), `/Game/Level/GAS/GameplayEffects/Curves/CT_XPRewardForEnemy` |

## Open items

- `MoveSpeed` is still not replicated.
- XP can still be paid twice for one enemy; the one-line `IsDead` check was not added.
- Enemies, the Burrower included, cannot run on a dedicated server until `AMyEnemyChar::BeginPlay` checks its widget.
- The client-side gives and effects in `OnRep_PlayerState` and `AMyEnemyChar::BeginPlay` still log errors; skipping them on clients (keeping the actor info and `bAbilitiesGiven`) would silence them.
- No XP while flying, and no damage numbers on ships and turrets: both are accepted limits of the airship work.
- A gunner's cannonball kills on sentinels credit the ship, while their turret kills credit them.
- Abilities, XP and level do not carry over a travel back to the lobby; nobody has said whether they should.
- The Burrower's health and XP at levels 2 to 4 depend on the enemy effects' and `CT_XPRewardForEnemy`'s curves, which were not read, and its XP on a kill by damage was never part of a PIE check.

## Related

- [[Redo3 Burrower]]: the previous page; the Burrower's constructor, death motion and the rest of the creature. [[Redo3 Engine Tools and Assets]]: the next page.
- [[Redo3 Mech Character]]: the mech's respawn path and the pilot guards in shared code.
- [[Redo3 Airship Flight and Controls]] and [[Redo3 Airship Turrets and Crew]]: the ship, its pilot, its gunners, turrets and crew damage.
- [[Redo3 Matches and Lobby]]: spawn protection, the lobby damage gate, fixed damage to team ships and the seamless travel.
- [[Redo3 Mech Sentinel Updates]] and [[MechSentinel Combat and GAS]]: the sentinels' GAS proxy and kill XP.
- [[Redo3 Beam Splash]] and [[Redo3 Beam and Gun FX]]: the abilities whose damage all this receives.
- Talal's notes: [[GameplayAbilitySystem]], [[PlayerState]] (where the player's ASC lives and is initialised), [[AttributeSet]], [[GameplayEffects]], [[GameplayAbilities]], [[Damage]] (meta attribute and SetByCaller), [[EnemyHitReact]], [[EnemyDeath]], [[RewardingXPAndLevelingup]].

[[Redo3 Burrower]] ← → [[Redo3 Engine Tools and Assets]]
