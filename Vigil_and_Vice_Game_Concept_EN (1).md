# VIGIL & VICE

**Every score leaves a trace.**

Game Concept Document

---

## 1. Overview

| | |
|---|---|
| **Genre** | Third-person open-city crime action with cooperative heists and player-driven investigation |
| **Players** | Cities of up to 1,000 residents, played in sessions of 64 to 128; crews of up to 4 criminals, units of up to 3 officers |
| **Online structure** | Official, rented, and owned City servers, plus a free Home City for up to 4 |
| **Platform** | PC |
| **Business model** | Premium purchase, City rental and ownership with revenue sharing, cosmetic skins only |
| **Target rating** | Mature |
| **Setting** | Procedurally generated cities of several archetypes |

**Vigil & Vice** is a game about crimes that do not end at the getaway. Criminal players plan and execute heists, grow an organization, and fight for a seat among their City’s criminal Dominions. Every job leaves evidence behind: a face on a camera, a shell casing, a plate seen by a witness. Police players follow that evidence, build a case, obtain warrants, and come knocking.

There is no campaign and no fixed story. A player creates a character and begins a life in crime or in the law. What happens next comes from the plans, partnerships, rivalries, and investigations of other players.

Criminals win by taking the money and leaving nothing that leads back to them. Detectives win by proving who did it.

## 2. Player Fantasy

**As a criminal:** “I planned it, we pulled it off, and they still don’t know it was us.”

**As an officer:** “Everyone thought that crew was untouchable. I found the one mistake they made.”

## 3. Design Pillars

1. **Every action leaves a trace.** Consequences come from evidence the player can understand, prevent, destroy, or exploit.
2. **Two complete careers.** Each side has its own action, progression, headquarters, and long-term goals. With AI fill on, neither needs the other to be online.
3. **Pressure without ruin.** Failure costs money, time, and advantage. No City and no ruleset can delete a character or a headquarters.
4. **Grounded satire.** The city is exaggerated and darkly funny, but its crimes, tools, and institutions obey consistent rules.
5. **The city is a stage.** The game is made of what players plan, run, and investigate. The map supports those systems and is not an attraction in itself.

## 4. World and Tone

### 4.1 The City as a Stage

The city must be believable, readable, and full of opportunity. It does not need to be deep. Roughly a quarter of the game’s design effort goes into the city, and the rest goes into planning, operations, investigation, factions, and roleplay. When a more detailed city competes with a better system for players, the system wins.

The game does not offer unique life stories for thousands of citizens, hundreds of enterable interiors, or pastimes such as golf or bowling. A place exists in the city if players can plan around it, steal from it, run a business in it, meet in it, or investigate it.

### 4.2 Procedural Cities

Every City is generated from a seed when it is created, and the layout then stays fixed for the City’s lifetime. Generation runs in six steps.

1. **Archetype.** The owner or studio chooses a type: coastal port, inland industrial hub, desert resort, or river delta. The archetype sets architecture, climate, and layout rules.
2. **Districts.** The city is divided into 8 to 12 districts from a set of types: Docks, Financial Row, Old Market, Heights, Strip, Suburbs, Rail Yards, Industrial, and Government Quarter. Each district receives generated traits within its type’s range: wealth, surveillance density, witness cooperation, police presence, and escape routes. A robbery in a wealthy, heavily watched district meets cameras and fast response. The same robbery in a poor district meets witnesses who saw nothing, unless the crew has mistreated them.
3. **Streets and buildings.** Streets, blocks, and buildings come from modular kits.
4. **Targets and landmarks.** Targets are placed from heist templates of every tier, each with its own security layout. Landmarks, such as the casino or the port authority, are generated for each City.
5. **Institutions.** Each Precinct receives a station, and the City receives a courthouse and a holding facility.
6. **Validation.** Before a City opens, automated checks confirm that every target tier exists in enough districts, every target has at least two viable approaches, roads and routes connect, and escape routes and police coverage are present. A seed that fails is regenerated.

**Seeds by City type.** Official Cities use curated, validated seeds. Rented and owned Standard Cities offer archetype, size, and a choice among validated seeds. Custom Cities accept any seed and the City editor. Seeds can be saved and shared. Every rented or owned City is created from a draft the owner has already seen and tested (see 11.13).

**Portability.** Equipment, heist templates, and rules are shared across all Standard Cities, and only the layout changes. A player’s headquarters interior belongs to the player, and its exterior address is generated in each City. A case that moves to another City is replayed from the scene as rebuilt from the origin City’s seed.

### 4.3 The Living City

Pedestrians and traffic come from a small set of archetypes, such as commuter, shopkeeper, guard, dockworker, and nightlife regular. They exist to serve the game’s systems:

- **Witnesses** notice crimes, report them, film them, and remember faces.
- **Crowds** provide cover and slow pursuits.
- **Shopkeepers and employees** follow shifts, closing times, and routines that make casing worthwhile and insiders valuable.

Citizens have no individual personalities or life stories, and schedules are simple: day and night, rush hour, shift change. Named recurring AI figures appear only where a system needs them, such as insiders, informants, fixers, hired specialists, and, where AI fill is on, crime bosses. City news turns notable events into headlines.

### 4.4 Places

Enterable places are those with a function. Everything else is a shopfront or an exterior.

| Place | Purpose |
|---|---|
| **Targets** | Banks, jewelers, warehouses, convoys, the port, and others from the heist templates |
| **Casinos** | Games played with in-game money only; also targets and laundering fronts |
| **Headquarters and businesses** | Player organizations, front businesses, and operations |
| **Social hubs** | Bars, clubs, diners, and safehouses where players meet, find partners, plan, and roleplay |
| **Law facilities** | Stations, courthouse, and holding facility |
| **Services** | Clinic, garage, and black market |

### 4.5 Identity and Roleplay

Players create a character with an appearance, a name, and an optional background. A cover job or a front business gives a criminal an everyday identity, and rank, uniform, and Precinct give an officer one. Phones, radios, and proximity chat are part of the world and leave traces. A character’s criminal record or case history forms the story so far. Factions have names, emblems, and ranks of their own.

Custom Cities can enable roleplay rules, such as naming conventions and communication restrictions.

**Starting out.** After creation, the player picks a career, and the first session begins in a place that belongs to it: an alley for a criminal, a squad room for an officer (see 9.1 and 10.1). Both openings follow the same rules.

- **Private and protected.** The opening is played in a private instance built from the streets of the City the player has joined, never a Home City, with AI civilians and opponents. It creates no traces, cases, or records, and other players cannot interfere, apart from new players of the same career who are placed together.
- **Real at the end.** It ends at the first real mission, when the player steps into the shared session and consequences begin.
- **Paced by skill.** Each step advances when the player shows the skill, so a fast player finishes sooner.
- **Skippable.** A player who has finished one opening can skip the other, and a refresher stays available.
- **Quick Play.** A player who does not choose a City is placed in a populated Official City.
- **Custom rules.** In a Custom City, the City’s rules apply from the first real mission.

### 4.6 Scale

The city is dense and compact. At standard size, crossing it by car takes about five minutes, so players meet often. Larger sizes suit larger sessions, and the simplicity of the world makes sessions of 64 to 128 possible.

### 4.7 Tone

The satire targets the city itself: a bank that advertises its security, a mayor who funds the police according to television coverage, a news station that names crews before the police do. The humor comes from institutions and people.

## 5. Moment-to-Moment Play

### 5.1 Movement and Stealth

Movement is weighty and readable: walk, sprint, crouch, vault, climb low obstacles, and drag bodies or bags. Carried loot slows the player and is visible to others.

Stealth is built on attention. Guards and civilians have visible awareness states: unaware, curious, alarmed, and reporting. A player can interrupt someone before the report is completed. Disguises grant access based on behavior as well as clothing: a “maintenance worker” who runs or enters a vault attracts attention.

### 5.2 Combat

Combat is third-person and cover-based, with short, dangerous firefights. A few hits put a player down. Weapons differ in noise, recoil, penetration, and the evidence they leave. Downed players can be revived by teammates.

Violence is always an option and usually an expensive one. Gunfire shortens police response time, adds charges, and leaves ballistic evidence.

Officers carry both lethal and non-lethal equipment: stun weapons, batons, less-lethal rounds, and restraints. Arrests earn significantly more merit than killings. Unjustified lethal force opens an internal review and costs rank progress.

### 5.3 Arrest and Surrender

A suspect can be arrested when downed, stunned, or surrendering. Surrender is a deliberate choice with a benefit: it removes resisting charges and cuts custody time by two minutes. An officer must physically restrain and escort the suspect, giving the crew a window to intervene.

### 5.4 Driving and Pursuits

Driving favors control and personality over simulation. Vehicles differ clearly in weight, grip, durability, and how memorable they are. A bright sports car is fast and easy to describe; a delivery van is slow and ignored.

Pursuits end when the police lose both sight and identification. Breaking line of sight is the first step. Changing vehicle or clothing and reaching an unwatched area completes the escape. Officers coordinate roadblocks, containment, and helicopter support according to their rank and budget.

## 6. Heists

Heists are the center of the criminal career. Each has four phases.

1. **Casing.** Visit the target, observe shifts and cameras, bribe or befriend insiders. Information gathered here appears in the planning room. Casing can itself be recorded on camera.
2. **Planning.** Choose approach, entry, exit, roles, vehicles, and equipment.
3. **Execution.** Manage guards, alarms, cameras, civilians, and the clock. Plans can fail partway and be improvised back into success.
4. **Aftermath.** Ditch vehicles, clean or destroy evidence, launder money, and decide whether to lie low.

**Crew roles** are Planner, Tech, Driver, and Muscle. Any player can perform any action; roles provide tools and bonuses. In solo play, hired specialists fill the other roles and accept simple commands.

**Example: Harbor Street Savings.** A quiet crew enters through the roof, loops the lobby camera, and drills the vault during a shift change. The slow drill lets them empty only part of the vault. They leave a drill bit pattern and a partial boot print. Both are physical traces, so on their own they cannot support a warrant. A loud crew fires a warning shot, takes the manager at gunpoint, and empties the vault. They earn far more, and leave twelve witnesses, two cameras, shell casings, and a getaway car half the street can describe.

Targets vary their guard routes, contents, and security upgrades between jobs, so a solved plan does not stay solved.

### The Planning Room

Planning is play. A crew can spend an hour or more in its planning room before it touches a target.

- **Dossier.** Built from casing and informants: floor plans, camera positions, guard routes, and shift times. Each item shows how reliable it is: confirmed, rumored, or outdated.
- **Routes.** Entry, exit, vehicles, safehouses, and escape paths are drawn on the map.
- **Timeline.** Roles, timings, and contingency branches: if the alarm sounds, switch to plan B.
- **Risk readout.** The board estimates which traces the plan will probably leave, based only on what the crew knows. Unknown cameras are not shown.
- **Rehearsal.** A training site replicates the target’s template, though not its exact layout.
- **Lock.** Crew members approve the plan and the split. Saved plans must be revised for new targets.

## 7. Traces and Investigation

### 7.1 The Trace System

| Trace | Sources | Criminal countermeasures |
|---|---|---|
| **Visual** | Cameras, witnesses, phones filming | Masks, disguises, camera loops, unwatched routes |
| **Physical** | Fingerprints, footprints, casings, blood, tool marks | Gloves, disposable tools, revolvers, cleanup |
| **Vehicle** | Plates, paint transfer, tire marks, traffic cameras | Stolen or cloned plates, vehicle swaps, chop shops |
| **Digital** | Phone records, access logs, transactions | Burner phones, signal jammers, slow laundering |
| **Social** | Informants, insiders, witnesses who recognize someone | Loyalty, fair payment, reputation, not being seen |

After each job, the crew receives a partial debrief listing risks a careful criminal would notice: “A camera across the street was not disabled.” It does not reveal what the police have found.

### 7.2 Building a Case

Cases are created by incidents and by tips. Officers never choose a player by name. Suspects appear as unknown figures until evidence identifies a character.

1. **Scene.** After an incident, the case team enters a preserved version of the scene and collects traces. A case that begins from a tip starts at the suspected site.
2. **Analysis.** Officers review footage, interview witnesses, send samples to the lab, and connect items on a case board. Weak or contradictory evidence can point the wrong way.
3. **Warrant.** The team submits the evidence to the court.
4. **Operation.** The team executes the warrant through a search, an arrest, or both.
5. **Verdict.** Admissible evidence determines which charges hold.

### 7.3 Warrants and Courts

The court follows fixed, visible rules, with no human judge and no waiting.

- A **search warrant** requires two different trace types from independent sources linking a suspect or property to the incident. It covers one property and specified items.
- An **arrest warrant** requires three trace types from independent sources, at least one of which places the suspect at the scene.
- **Active incidents** need no warrant: officers may arrest someone caught in the act or in continuous pursuit.
- **Unlawful searches** make the resulting evidence inadmissible and penalize the officer.

At trial, each charge is judged separately. The verdict screen shows both sides which evidence convicted, which was rejected, and why. Criminals learn from their mistakes; officers learn from theirs.

### 7.4 Fair Play Between Players

- A case expires after six hours of the suspect’s active Standard criminal play. Logging off does not run down the clock.
- If a suspect moves to another Standard City, the case and its evidence move too. Officers there, or AI detectives where AI fill is on, continue it at normal pace, and the original team keeps merit for the evidence it filed.
- Warrants against a player can be executed only while that player is online in the City. The warrant team, human or AI, goes to the suspect’s session.
- The same officer cannot receive two consecutive cases against the same character.
- Officers see only information attached to their case. They never see live player locations, private messages, inventories unrelated to the warrant, or account identities.
- Officers cannot investigate characters on their own account or their recent teammates.
- City owners and administrators cannot view or alter evidence, cases, or verdicts. Removing an assigned officer returns the case to the City’s open cases.

## 8. Consequences

An arrest recovers the loot the suspect is carrying. When the suspect reaches the holding facility, the court delivers a verdict, and the verdict sets the penalty.

| Charge level | Examples | Custody | Financial and business penalty |
|---|---|---|---|
| **Minor** | Theft, store robbery | 5 minutes | Fine |
| **Serious** | Bank robbery, armed robbery | 10 minutes | Seizure of proceeds and illegal equipment |
| **Major** | Cartel or Network scores, attacks on officers | 15 minutes | Seizure, and one front business suspended for two business days |

**Limits on loss.** Fines and cash seizures together never exceed 20% of liquid cash or the proceeds of the charged crimes, whichever is lower. Carried loot is separate. Headquarters, skills, and permanent upgrades are never removed. Seized vehicles can be bought back.

**Custody is playable.** Time counts only while the player is in the holding facility. Players can pay a release fee in game money to leave immediately, work to shorten the stay, trade information with other inmates, recruit contacts, or attempt a short escape. A successful escape ends custody but leaves the character wanted, with harsher charges if caught again. Crewmates can ambush the escort before the prisoner reaches the holding facility.

Disconnecting during a chase or raid leaves the character in the world for 60 seconds.

## 9. Criminal Career

### 9.1 The First 30 Minutes

A criminal begins with nothing. The opening is a street education that teaches by doing, leaves room to improvise, and gives few instructions. It ends at the first real score.

| Time | Where | What happens | What it teaches |
|---|---|---|---|
| 0–3 min | **The alley** | The player wakes in an alley at dawn with a cracked phone, a few dollars, and one contact: a Fixer. Searching pockets, bins, and doorways yields the first items. | Movement, interaction, inventory |
| 3–9 min | **The block** | The Fixer sends a first hustle: collect a bag from the back door of a closed shop and carry it to a corner. A shopkeeper’s awareness, a neighbor filming, and a camera make it risky. A local tough demands a cut, and the player can pay, fight, or run. | Stealth and awareness states, carrying loot, threat and combat |
| 9–13 min | **The debrief** | The Fixer lays out what the player left behind: a boot print, a face on the camera, a witness. The player earns a first payment and buys gloves and a mask on the black market. | The five trace types and their countermeasures |
| 13–19 min | **The bar** | The Fixer’s bar is the player’s first social hub. Other new criminals gather there, and partnerships can begin. A player who is alone can hire an AI specialist. The Fixer explains the tiers and offers a first real score. | Partnerships, hiring, buying equipment |
| 19–25 min | **The target** | The crew cases a copy of a pawn shop: shift times, a camera, one guard. In the back room of the bar, it plans on a table: entry, roles, a vehicle, and the getaway. It picks or steals a vehicle. | Casing, planning, driving |
| 25–30 min | **The first score** | The crew leaves the bar and steps into the shared session. The prompts stop. The pawn shop is a real target, and the traces, witnesses, and case that follow are real. | Everything above, without help |

**Failure costs nothing in the opening.** A player caught during the hustle is released by the Fixer with a warning and a preview of what custody would cost.

**After the first score.** The proceeds rent the crew’s first garage, which becomes its headquarters.

### 9.2 Progression

| Tier | Organization | Typical targets | New systems |
|---|---|---|---|
| **1. Crew** | You and a garage | Stores, pawn shops, cargo vans | Casing, basic tools, first hires |
| **2. Syndicate** | Specialists and front businesses | Banks, jewelers, warehouses | Laundering, insiders, district influence, operations |
| **3. Cartel** | Presence across districts | Armored convoys, casino, port customs | Rival crews, territory, corrupt AI contacts |
| **4. Network** | Citywide power | Federal reserve vault, military research depot | Multi-district operations, the bid for a Dominion seat |

### 9.3 Headquarters and Crew

Each criminal owns a separate organization and headquarters. Crews agree on the split of each score in the planning room. The headquarters begins as a rented garage with a basic planning table, rented with the proceeds of the first score, and grows through interior upgrades: a full planning room, armory, workshop, vehicle bay, laundering office, and lounge. Each room adds a real capability.

Hired specialists have skills, fees, personalities, and loyalty. An underpaid or abandoned specialist may quit, demand more, or talk to the police.

### 9.4 Economy

Upkeep is charged once per **business day**, which equals 45 minutes of active criminal play. Time offline or in custody does not count.

| Tier | Upkeep per business day | Total take per major score, before the split |
|---|---|---|
| Crew | $1,500 | $6,000–12,000 |
| Syndicate | $12,000 | $40,000–90,000 |
| Cartel | $60,000 | $200,000–450,000 |
| Network | $200,000 | $700,000–1,500,000 |

Upkeep is meant to force choices, not repetition. The player decides between a larger crew and better equipment, a risky score now and a safer one later, or a second front business and a lower profile.

Money is one reward among several. Specific jobs yield blueprints, insiders, codes, and vehicles that cannot be bought.

**Insolvency** suspends services gradually: first research, then specialists, then front businesses. Small jobs remain available and cost nothing to prepare. Paying the debt restores what was suspended.

### 9.5 The Criminal’s Code

How a crew behaves changes how the city treats it. A crew that avoids harming civilians finds fewer willing witnesses and more willing insiders. A violent crew collects protection money faster and attracts informants. No code grants legal immunity.

### 9.6 Operations

Heists are bursts. Operations are slow burns that run for days and make money with every cycle. They unlock at the Syndicate tier and grow with each tier after it.

**Types.** Drug supply chains, smuggling routes, protection rackets, counterfeiting, and illegal gambling. The game treats each as a chain of abstract steps: supplies, production or acquisition, distribution, and laundering.

**Lifecycle.**

1. **Setup.** Choose a site, equipment, staff, and supply route.
2. **Cycles.** A cycle is one business day of active play by any crew member. Each cycle produces income and leaves small traces: vehicle trips, phone records, cash deposits, and neighbors who notice something. Nothing accrues while the crew is offline.
3. **Exposure.** Traces accumulate. Witnesses, informants, and detectives can connect them, and a tip may start a case.
4. **Closure.** The operation ends in a raid, a sale, or a shutdown chosen by the crew.

**Levers.** Scale raises income and visibility together. Varied routes, cover businesses, slower laundering, paid loyalty, and corrupt AI contacts, once unlocked, lower exposure and output. A careful operation earns less and lasts longer.

**Longevity.** Each operation tracks its days running. The season’s longest-running operation that stays uncaught earns recognition in the rankings.

## 10. Law Enforcement Career

### 10.1 The First 30 Minutes

An officer begins as a rookie in a Precinct. The opening is a structured process in which each station teaches one part of the job. It ends with the first real case.

| Time | Where | What happens | What it teaches |
|---|---|---|---|
| 0–3 min | **The squad room** | The player wakes in a chair in the squad room of the Precinct chosen at creation. The desk sergeant issues an ID and a personnel file and points to a locker. Rookies starting at the same time share the room and can form a unit. | Movement, interaction, radio |
| 3–7 min | **Orientation** | A sergeant briefs the rookie class on the state of the City: which Dominion is under Watch, the Precinct’s recruitment bonus, and the rules of engagement. | The factions, Counterweight, rules of force |
| 7–12 min | **Locker and drills** | The player collects a sidearm, less-lethal tools, restraints, and an evidence kit. In the drill room, instructors teach arrest and restraint, then run a decision drill: a suspect reaches for a phone, and the player chooses lethal force, less-lethal force, or holding fire. | Arrest and surrender, use of force and its effect on merit |
| 12–16 min | **The lab** | In a mock crime scene, the player collects one trace of each of the five types and builds a case board. The instructor shows the court’s thresholds: two independent trace types for a search, three for an arrest. | Traces and warrants |
| 16–26 min | **Ride-along** | The player rides with an AI field training officer and answers a store burglary call. The suspect flees, and the player pursues or arrests. At the scene, the player collects traces, identifies a second suspect, requests a warrant, and searches the suspect’s apartment. The verdict screen shows what convicted. | Driving, pursuit, scene work, the full loop |
| 26–30 min | **The first case** | The training officer stays at the curb. The player steps into the shared session and takes a real case from the Precinct’s board. | Working alone |

**Choosing a Precinct.** The Precinct is chosen at creation. The selection screen shows each Precinct’s size and active bonuses, so recruiting Precincts are easy to see.

**The first case.** It is drawn from the City’s open cases, so it may connect to the actions of other players. If none exists, a minor incident is generated for the rookie, even where AI fill is off. It pays full merit, and the Precinct’s recruitment bonus applies from the first minute.

### 10.2 Progression

| Rank | Role | Unlocks |
|---|---|---|
| **Officer** | First response and basic cases | Patrol, pursuit, arrests, scene collection |
| **Detective** | Organized crime cases | Surveillance, informants, financial records |
| **Unit Lead** | Runs a case team | Stakeouts, undercover AI agents, tactical raids |
| **Commander** | Leads a division of a Precinct | Allied officers, citywide operations, task forces |
| **Chief** | Leads a Precinct | The Precinct seat, Precinct budget and recruitment |

Rank widens the scope of cases; it does not override the rules of evidence. Commanders and Chiefs can still take the field.

### 10.3 The Case Unit

Officers grow a case unit as criminals grow an organization. Each officer starts with a personal case unit and upgrades its forensics lab, evidence room, motor pool, intelligence desk, and tactical team, recruiting AI staff with their own specialties. At Commander rank, the unit becomes a division of the officer’s Precinct, the faction every officer belongs to (see 11.6).

Closing cases earns **merit** for rank and **budget** for the unit. Patrol and basic cases are free; advanced operations spend budget. Weak cases, property damage, civilian harm, and unlawful searches reduce funding. Arrests without convictions earn little.

Each account holds one Standard criminal and one Standard officer. They progress separately and cannot exchange money, items, or case information through the game.

### 10.4 The Briefing Room

Investigations are planned too. A case unit has a briefing room with a case board, a surveillance schedule, and a raid plan in which roles, entry points, and timing are assigned. A risk readout shows what the suspect might notice. Detectives use informants, financial records, and surveillance to find patterns in operations before a case exists.

## 11. Cities

### 11.1 A City Is a Server

Each City is a persistent, procedurally generated city with room for up to 1,000 residents, all of whom can be online at once. Players find Cities through a server browser showing name, residents online, ruleset, session size, AI fill, language, region, and ping. They can filter, favorite, and apply for residency.

| City type | Who runs it | Cost | Ruleset | Availability |
|---|---|---|---|---|
| **Official** | The studio | Included | Standard | Always public |
| **Rented** | A player or group | Paid for 1, 7, 30, or 90 days | Standard or Custom | For the rental period |
| **Owned** | A player or group | One-time purchase | Standard or Custom | For the life of the online service |
| **Home City** | Each player, for up to 4 people | Included | Standard | While its host or an invited friend is in it |

A City that uses the Standard ruleset is a **Standard City**, whether it is Official, rented, owned, or a Home City. A player can be a resident of several Cities.

**Rental.** When a rental ends, the City is archived with its settings and history, and renewing restores it.

**Ownership.** An owned City never needs renewal. After 30 days without players it goes dormant, and the owner can reactivate it at no cost. If the online service is to close, owners receive at least 12 months’ notice.

**Creation.** A City is never generated at the moment of purchase. It is created exactly as the owner saw it in a draft (see 11.13).

**Earnings.** Owners of Rented and Owned Cities share in the revenue those Cities bring in (see 13.3). They also hold administrator powers (see 11.14).

The Home City is a private space for practice and for playing with friends. It has no Dominions or Precincts, and AI fill is always on.

### 11.2 Sessions

A City is played in sessions of **64, 96, or 128 players**, a size the owner chooses. Sessions open and close with demand. Players join their partners’ session when a place on their side is free, and queue when it is not.

| Shared by the whole City | Local to each session |
|---|---|
| Dominions, Precincts, and their seats | Pursuits and firefights |
| District influence and landmark ownership | Heist targets and their current state |
| Cases, criminal records, and property | Traffic, civilians, and weather |
| News and rankings | Who the player can meet |

Each landmark can be contested in only one session at a time, so the City never records two owners.

### 11.3 City Composition and Session Limits

A City reserves places for each side, so neither can crowd out the other.

| Reference City | Places | Factions | Faction limit |
|---|---|---|---|
| Outlaws | 700 | 4 Dominions | 100 active members each |
| Law | 300 | 4 Precincts | 75 active members each |

An active member is one who has played in the last 14 days. Dominions hold at most 400 outlaws, so at least 300 outlaw places remain for independent crews. Every officer belongs to a Precinct. Law places stay reserved even when empty. These figures are the reference configuration, and each City sets its own within limits.

Sessions follow the same principle.

| Session size | Outlaw places | Law places |
|---|---|---|
| 64 | 44 | 20 |
| 96 | 66 | 30 |
| 128 | 88 | 40 |

Three law places in each session are held for warrant teams arriving from other sessions. No single faction may take more than 40% of its side’s places in a session.

### 11.4 AI Fill

The owner decides whether bots fill places that real players leave empty.

- **On:** AI crews, officers, and recurring crime bosses take empty places and leave as people join. AI detectives work open cases, including when no human officer is available.
- **Off:** only people play those roles. Cases wait for human officers and expire normally. In Standard Cities, a score pays 40% of its value while no human officer is online in the City, because it carries little risk.

Civilians, guards, routine police response, and hired specialists are part of the world and are always present. Bots cannot hold titles or appear in rankings. Official Cities keep AI fill on.

### 11.5 Meeting Partners

Co-op starts in the street. A player who walks up to another can offer a partnership. If the other player accepts, they become partners: criminals form a crew of up to 4, and officers form a unit of up to 3. Partners stay on each other’s list and agree on the split of each score before it starts. Partnerships can also begin during the openings, where new players of the same career are placed together when possible.

An offer is delivered only to a player in the same career. Otherwise the sender sees the same “no answer” as for an ignored offer, so partnership requests cannot be used to unmask criminals. Players can block others or turn offers off.

### 11.6 Dominions and Precincts

Each City holds several competing factions on each side, so the power at the top is shared by a handful of rivals, never by one player.

**Dominions** are criminal factions. Each has one seat, held by its leader, and a member limit.

- **Claiming a seat.** A vacant seat can be claimed by a Network-tier player who leads at least two districts. Competing claims are settled at Succession.
- **Succession.** A Succession Night takes place weekly at a time the owner sets. Each seat’s holder defends it against the top challenger in a dedicated session, with up to 12 players a side and 8 officers. A deputy or crewmate can defend for an absent holder. If nobody defends, the seat passes. The first Succession of a season is in week 3.
- **Downfall.** A conviction on a major charge strips the leader of the seat. The Dominion continues under its top-standing member until the next Succession.
- **Membership.** Leaders and lieutenants invite players. Members share a faction channel, discounts on a common armory, and planning tools. Independent crews can stay unaligned.
- **Reward and cost.** The holder gains the Dominion headquarters, their name in City news, and a 10% tax on AI-run businesses in the districts the Dominion leads. Upkeep rises by half, and cases against the leader pay officers double.

**Precincts** are the law’s factions. Each has one seat, the Chief, and a member limit.

- **Choosing a Chief.** A weekly Review selects the Commander with the best merit record. A Chief can be removed for misconduct.
- **Membership.** Every officer chooses a Precinct at creation and can change once per season. Members share a central archive of closed cases, training, and recruitment support.
- **Rivalry.** Precincts compete in rankings for merit and closed cases, and recruit new officers with the bonuses described in 11.7.
- **Task forces.** The Chief of the lead Precinct on a Dominion under Watch directs the task force against it. When evidence in a case points to a Dominion, the case goes to that task force, and its members rotate.

One account can hold only one seat at a time. Losing a seat never removes the player’s organization or headquarters.

### 11.7 Counterweight

Counterweight is the system that stops either side from suppressing the other. It measures how far outlaws outnumber officers online in the City, compared with the reserve ratio, and adjusts rewards and appeal for the weaker side.

**Pressure** is measured over a rolling week. At the reference ratio of 700 outlaw places to 300 law places, pressure is 1.0. At peak hours, 490 outlaws and 140 officers online give a ratio of 3.5 to 1, against a reserve ratio of about 2.3 to 1. That is a pressure of 1.5.

| Level | Pressure | Every officer | Lead Precinct | City |
|---|---|---|---|---|
| **1** | 1.15 and above | +15% merit XP | +10% case budget | Public recruitment notice in the server browser |
| **2** | 1.4 and above | +30% merit XP; lab results 25% faster | New officers earn +50% XP for 14 days and start with a full loadout | Faster AI backup response, where AI fill is on |
| **3** | 1.8 and above | +50% merit XP; lab results 50% faster | Double case budget against the Dominion on Watch, plus extra AI staff | Federal task force joins operations against the Dominion on Watch, where AI fill is on |

**The Watch.** The Dominion with the highest strength is placed under Watch each week. Strength combines active members online, tier, district influence, and recent major scores. The Precinct with the fewest active officers becomes the lead Precinct. A small Precinct facing a large Dominion becomes the best place for a new officer to start.

**Underworld Windfall** is the reverse. When officers outnumber outlaws well beyond the reserve ratio, pressure falls below 0.85, and outlaws receive +15% score payouts and +15% XP. Below 0.7, they receive +30% XP, +25% payouts, and lighter patrol density.

**Rules.**

- Counterweight counts only people, never bots.
- Counterweight changes progression speed and appeal. It never changes evidence thresholds, verdicts, or custody times.
- Levels rise quickly and fall only after 48 hours of recovered balance, so players do not time their joining around them.
- Buffs apply to the career that receives them and cannot be converted into progress in the other.
- Current levels, buffs, and the lead Precinct are visible in the server browser and in City news, so new players can see where they are most needed.

### 11.8 Customization

Every owner chooses the ruleset when creating the City. A Standard City can never become Custom, or the reverse.

| Setting | Standard | Custom |
|---|---|---|
| Name, emblem, description, City news | Yes | Yes |
| Public, password, or approved-list access | Yes | Yes |
| Administrators, kicks, bans | Yes | Yes |
| Time of day, weather, local events | Yes | Yes |
| Session size and AI fill | Yes | Yes |
| Succession day and time | Yes | Yes |
| Law and outlaw places, faction count and limits | Locked | Adjustable |
| Counterweight levels and values | Locked | Adjustable |
| Economy, upkeep, rewards | Locked | Adjustable |
| Police response and AI crime density | Locked | Adjustable |
| Evidence thresholds and custody times | Locked | Adjustable |
| Weapons, vehicles, available careers | Locked | Adjustable |
| Archetype, size, and seed | Validated options | Any seed |
| City editor: targets, security, roadblocks, props | No | Yes |
| Roleplay rules | Off | Adjustable |
| Season length and resets | Official calendar | Adjustable |

The City editor modifies the generated map. It does not add streets or buildings. Settings can be saved as presets and shared. Changes to session size, rewards, rules, or layout take effect after an announced restart.

### 11.9 Characters and Progression

- **Standard career.** Money, equipment, headquarters, rank, and criminal record belong to the account and travel between all Standard Cities, including Official and Home Cities.
- **Custom career.** Each Custom City has its own local characters. Nothing earned there can leave.

This lets owners reshape their City without turning it into a shortcut for the Standard career. In password, approved-list, and Home Cities, cases against players pay the same as AI cases, which removes the incentive to stage arrests among friends.

### 11.10 Property and Territory

Every address holds private interiors: two players can own units behind the same door without sharing a room, so a new resident always has somewhere to live and work.

Competition happens over **district influence** and **landmarks**, such as the casino or the port authority. Both belong to the City where they are won. Influence is earned through activity and resets partially each season. Landmarks give prestige and bonuses for one season.

### 11.11 Seasons and Rankings

Standard Cities share 12-week seasons, each with a citywide storyline, new targets, and new equipment. Each City ranks its most notorious Dominions and crews and its most effective Precincts. A global ranking counts only activity in public Standard Cities, Official Cities included. Headquarters, case units, faction membership, and personal progression carry over between seasons. Standing starts again, and seat holders defend their seats at the first Succession.

### 11.12 Owner Conduct

City names, descriptions, emblems, and news follow the game’s content rules and can be reported. The studio can remove content or delist a City. Owners cannot sell advantages, as set out in 13.1.

### 11.13 Drafting a City

No City is rented or bought blind. Any owner of the game can open a **draft** for free, and every sale of a City starts from one.

1. **Set up.** Choose the ruleset, archetype, size, and district count.
2. **Explore.** Generate the City, fly over it, walk it, and view it on a map showing districts, targets, landmarks, and district traits. Regenerate as often as desired.
3. **Edit.** In a Custom draft, place, move, or remove buildings, targets, security, roadblocks, and props, and see the result at once, with undo. A Standard draft offers validated seeds, and no edits.
4. **Test.** Fill the draft with AI crews and officers at any population and run it alone or with invited friends. An accelerated simulation runs a week of City life in about an hour and reports heists per day, arrests, time to close cases, income spread, Counterweight levels, and districts nobody visits. Simulations show how the City plays, not how many people will join.
5. **Decide.** Rent or buy the draft, or discard it.

**What you saw is what you get.** Renting or buying creates exactly the City that was drafted, with its seed and edits, and the studio never regenerates or alters it. Custom owners can keep editing after purchase. Drafts are kept for 60 days after the last edit and can be shared as read-only previews, so an owner can show a City to an audience before committing.

### 11.14 Administration

Every owner holds administrator powers over their City, and can appoint co-owners, administrators, and moderators with narrower powers.

| Role | Powers |
|---|---|
| **Owner** | Everything below, appointments, and the City’s earnings dashboard |
| **Administrator** | Access control, settings allowed by the ruleset, scheduled events, announcements, City news, session size, AI fill, Succession time |
| **Co-owner** | Owner powers, except transferring the City |
| **Moderator** | Mute, kick, and temporary bans within the City |

**Limits.** Administrators cannot view or alter evidence, cases, or verdicts. They cannot grant themselves money, items, rank, or seats, and cannot change another player’s Standard career. Administrator actions are logged and visible to the studio. A City ban never affects the player’s account elsewhere.

## 12. Audience and Positioning

The core audience is adults who enjoy cooperative heist games and games where planning matters. The secondary audience is players drawn to detective work, deduction, and police roleplay.

| Reference | What it does well | What Vigil & Vice adds |
|---|---|---|
| Grand Theft Auto and roleplay servers | Open city freedom and social stories | Police and justice enforced by game systems, without staff moderation or acting |
| Payday series | Cooperative heist tension | Consequences that continue after the mission ends |
| APB: All Points Bulletin | Criminals against enforcers in one city | Investigation and evidence as a second way to fight |
| Battlefield rented and player-hosted servers | Communities with their own rules and a server browser | A city that remembers its crews, cases, and territory |

The comparison with Grand Theft Auto is one of genre. Where GTA invests in the world, Vigil & Vice invests in the systems between players.

## 13. Business Model

### 13.1 Principles

- **One purchase for the game.** It includes Official Cities and a Home City.
- **Skins only.** Beyond the game itself, real money buys cosmetic skins and City rental or ownership, and nothing else. No purchase affects money, equipment, rank, progression speed, evidence, or odds. In-game money cannot be bought with real currency.
- **No loot boxes.** Every paid item shows exactly what it is.
- **Casinos use in-game money only.** Real currency cannot be deposited, staked, or won, and casino prizes are never cosmetics.
- **No advantages for sale.** Owners cannot charge real money for entry, roles, items, or advantages.

### 13.2 Cosmetic Skins

Skins cover clothing, vehicle and weapon finishes, headquarters décor, and faction livery. They belong to the account and work in every City. A skin gives no concealment or recognition bonus: witnesses, cameras, and the evidence system treat it as the character’s normal appearance.

### 13.3 The City Partner Program

Rented and Owned Cities earn their owners a share of the revenue they generate. Official Cities and Home Cities do not.

A streamer or community leader who rents or buys a new City and brings an audience to the game earns from those players, while the studio gains new players, cosmetic buyers, and long-term communities.

**Two revenue streams**

1. **Acquisition.** The net revenue from game purchases by new players who arrive through the City’s invitation link or code. A purchase counts when it is the buyer’s first and takes place within 30 days of using the link.
2. **Cosmetics.** The net revenue from skins bought while the buyer is in the City.

**Reference share**

| Active residents per month | Share of net revenue |
|---|---|
| Up to 249 | 10% |
| 250 to 499 | 15% |
| 500 or more | 20% |

Net revenue is revenue after platform fees and taxes. Payments are made monthly, after a 30-day hold for refunds. Owners can apply earnings against rental and ownership fees. Co-owners can split earnings as they choose. Every cosmetic purchase tells the buyer that part of it supports the City’s owner.

**Fair play.** Refunded and charged-back purchases do not count. Purchases by the owner or by linked accounts do not count. Unusual patterns are reviewed, and earnings can be withheld for breaches of Owner Conduct.

### 13.4 The City Ledger

Each City keeps a ledger of what was sold there: each skin, the number of players who bought it, the net revenue attributed, the owner’s share, and the status of that share (held, payable, or paid). Owners see aggregate figures and never the identities of buyers. Entries cannot be edited and are open to the studio for audit. The same ledger records acquisition purchases.

## 14. After Launch

Expansions deepen the conflict between the two careers:

1. **Player corruption:** recruiting player officers as sources, leaking information, and internal affairs investigations.
2. **Undercover operations:** opt-in missions where a player officer infiltrates a crew that has accepted the risk.
3. **New archetypes:** an island resort, a northern port, and a mountain city, each with new target templates.
4. **Local co-op:** split-screen for two players in the Home City.
5. **Crisis Nights:** a separate, opt-in mode where the City goes completely off the rails with experimental weapons, masked vigilantes, and a very large creature on the loose. It is also available as a preset for Custom Cities. Nothing that happens there affects the Standard career.

---

**Criminals build their power. Detectives take it apart. The city remembers both.**
