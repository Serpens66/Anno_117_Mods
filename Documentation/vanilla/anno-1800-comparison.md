# Anno 1800 to Anno 117 porting comparison

Reviewed 2026-11-10 against the installed Anno 117 PC Update 3.0 archives and the local Anno 1800 main export. This comparison covers selected native contracts. The linked Serp helper example has its own package scope. Repeat the feature audit for the target build and mod before choosing an implementation. [Feature audit](research.md) · [Loader and porting](../foundations/loader-and-porting.md)

## Which local sources to use

The following source identities describe the 2026-11-10 comparison. Resolve their optional path fields through the local configuration. Each PC can supply its own locations. Public references are listed separately in the source register. [Setup](../setup.md) · [Sources](../reference/sources.md)

| Source | Use in a 117 investigation |
| --- | --- |
| 1800 shared-mod knowledge base (`anno1800DocsPath`) | The broader 1800 reference covers triggers and saves, shared Lua, multiplayer, InfoTips, graphics and offline loader checks. Start with its coverage and discrepancies. Use its source tracing and validation methods for 117 and recheck the contracts in 117 Vanilla. [Public documentation](https://github.com/Serpens66/Anno-1800-SharedMods-for-Modders-/tree/main/Documentation) |
| 1800 starter kit (`anno1800StarterPath`) | The smaller starter kit has an audit template, a worked harbor field edit and a reward-pool guide. Its documented 1800 offline results belong to the recorded inputs and evaluator. |
| 1800 main Vanilla extract (`anno1800VanillaPath`) | The local comparison input. It supplies the main assets, templates, property definitions and defaults, datasets and language exports. The exact originating game update is unverified. Other snapshots in the parent directory are separate sources. |
| 117 Vanilla extract and installed archives (`vanillaPath`, `mainDataPath`) | The 117 inputs inspected on 2026-11-10. The checked asset, template, property, dataset and language files match the local manifest. The installed archive inventory matched all 40 manifest entries by name, size and modification time. |
| Optional notes (`researchNotesPath`) and sample packages (`referenceModsPath`) | The inspected notes include `modloader-changes.md`, a historical loader note, and `info.txt`, Serp's range and old allocation marker. The sample collection contains reference packages for quests, Lua/UI and ambient settings. Treat their metadata, files and author-reported behavior as distinct evidence. Keep machine-specific paths in the ignored local configuration. [Setup](../setup.md) · [Sources](../reference/sources.md) |

The local Red Sea Albion and AmbientClearView packages use a plain-text `.xml.lnk` with a virtual path to a sibling `.noxml` file. This shows the intended replacement layout. Support for the example on 3.0 and its interaction with other mods remain untested. The nearby Windows shortcuts in the research folders serve a different purpose. [Loader file structure](https://jakobharder.github.io/anno-mod-loader/file-structure/#link-files)

For later research, see the [117 indexes and 1800 workflows](../reference/sources.md#research-leads-from-the-anno-1800-workspace) and [private tool locations](../tools/README.md#additional-research-tools).

## Reused structures and changed contracts

**Harbor radius.** Both main exports have one full asset `2001241`, template `BuildingBaseTiles`, with no base asset and explicit `Values/BuildingBaseTiles/HarbourConstructionAreaRadius=28` and `HarbourConstructionAreaDistanceToEdge=2`. The 117 metadata declares the radius an integer. The 1800 asset also has `HarbourConstructionAreaRadiusCreativeMode=56` and its metadata declares that field. The field is absent from the checked 117 schema and main asset. In 117 the harbor colors are grouped by accessibility mode, and the icon path differs. Scope any port to the audited field. Placement restrictions and engine use require game checks. See the two main asset files at 1800 line 734703 and 117 line 186105, and 117 metadata at line 25725.

The construction-category helper provides a scoped example of porting a Serp package. [Serp helper comparison](../mods/porting-examples.md)

**Reward pools.** In both games `RewardPool` and `RewardItemPool` templates provide the `RewardPool` property and the `ItemsPool/Item` vector. 117 defaults give `MinAmount`, `MaxAmount` and `Weight` a value of 1 and `GenerateUniqueRewards` a value of 1. The metadata declares `ItemGroup` as an asset-group reference. Check whether the entry has an actual group value because native entries can contain an empty `ItemGroup`.

| Field | 1800 main schema | 117 3.0 main schema |
| --- | --- | --- |
| `RewardPool/ItemsPool/Item/ItemLink` | `Product`, `Item`, `RewardPool`, `RegionRewardPool`, `BuildPermit` | `Product`, `Item`, `RewardPool`, `RegionRewardPool` |
| `Reward/RewardAssets/Item/Reward` | The 1800 ItemLink types plus `ResourceRewardPool` and `Session` | The 117 ItemLink types plus `Session` |
| `RegionRewardPool/RewardPools` | `Region`-keyed array. Keys include `Moderate`, `Colony01`, `Arctic`, `Africa` and `Mod1` through `Mod3`. | `Region`-keyed array with `Meta` (0), `Roman` (7), `Celtic` (8) and `Egyptian` (12). |

The 1800 money-pool asset `150038` uses template `ResourcePool` and property `ResourceRewardPool`. The asset, template and property are absent from the inspected 117 main export. For a 117 contract example, Dorian `31099` explicitly references `64766` at `ContractProvider/ItemRewards/Item/ItemRewardPool`. Pool `64766` links through `ItemsPool/Item/ItemLink` to pool `83452`, which links to specialist `44191`. The parent includes zero-weight entries and a weighted entry with no link and both amounts set to zero. Those serialized values do not establish how the engine normalizes nested weights, handles empty entries, or applies unlock and uniqueness checks. See 117 assets at lines 438172, 1292537, 1283662 and 1336287, metadata at 48100–48197, defaults at 6163–6169 and 6202–6204, and the `Region` dataset.

## Old names and new systems

**Expeditions.** The 1800 main export contains 200 exact `Expedition` template instances. Asset `800103` points to an event pool and a reward, and 1800 defines `ExpeditionEvent`, `ExpeditionFeature` and the `ExpeditionAttributes` dataset. The corresponding templates, dataset and example GUID are absent from the checked 117 main export. 117 still has names such as `expedition_return_a7.cfg` in assets, an `OpenExpeditionShipMenu` setting in console XML and the `Expedition` enum in `data/script/types/generated/halo/enums/shipstatesa7.lua`. Those hits establish retained references or declarations. Treat an old expedition recipe as unsupported by this data and assess a new 117 quest or contract on its own native chain.

**Aqueducts and production.** The 1800 oil power plant `100780` uses `Powerplant/IndustrializationDistance` and the 1800 consumer schema includes `Electrifiable/ElectricityBoost`. The 117 main schema lacks those property contracts even though legacy electricity and power-plant labels appear in datasets. The 117 water network has separate producer, segment and consumer properties. Basins `19691` (Roman), `29524` (Roman Celtic) and `149791` (Egyptian) explicitly supply `AqueductProducer/WaterVolumeSupply=100`. Connector `149792` references the Egyptian basin through `AqueductSourceBuilding`. Sandarac field `8579` declares an optional consumer with demand `5`, unlock reference `38551` and productivity buff `28480`. That buff declares source category `Aqueduct`. The consumer default is `None`, and `AqueductConsumptionType` lists `None`, `Optional` and `Mandatory`. Audit source availability, the regional network and the intended consumer separately. The English and German exports both resolve the unlock and buff Oasis IDs. Connection rules and production effects still need runtime checks. [Patch 3.0 notes](https://www.anno-union.com/updates/anno-117-pax-romana-patch-3-0/)

**City Status.** Economy feature `1010000` supplies `EconomyFeature7/CityStatusFeature/Region`, keyed by the 117 `Region` dataset. Its `Roman/CityStatusList` links status `1929` to a `RequiredPopulation` entry for tier `1494`. The next Roman entry links status `3559` to the same tier with an explicit count of 200. Status assets hold their own settings, including incident intervals, and `ConditionCityStatus/TargetCityStatus` accepts a `CityStatus` asset. The generated area population and need attribute bindings expose additional lookup declarations. Keep the status asset, its population thresholds and the condition consumer separate when researching an edit. [Patch 3.0 notes](https://www.anno-union.com/updates/anno-117-pax-romana-patch-3-0/)

## Projectile spawns and notification buttons (2026-12-30)

PC 3.0.2, static inspection only. All 42 installed RDA names, sizes and modification times matched the 2026-12-18 manifest. Checked the hashes of the five main config inputs and cited generated declarations against that manifest. SHA-256 prefixes for 117 assets, metadata, templates and defaults are `77f5c56e80f6b633`, `f75ecd518ccca898`, `3e89dfebddbb3aa5` and `9d2c564a72b4a6e2`. The 1800 comparison uses the local main assets (`08b6cc7023aa1d83`) and properties-toolone.xml. All RVAs below refer exclusively to the installed Win64 Anno117.exe, SHA-256 `82aa2c5e0d36c1e13fc06d5903decac13708e4952ea0bf88725dfdb33a68e3e5`. Used pefile 2023.2.7 and Capstone 5.0.7 to follow field-name references, readers and consumers. No loader, game, save or multiplayer test.

### Projectile impact

1800 projectiles 1048 and 105525 use scalar `Projectile/SpawnImpactObject` (1889 and 105528). In 117 the working candidate is **Values/Projectile/OnImpact/SpawnObject/Item/Object**. The template at templates.xml line 14357 supplies Projectile. Metadata at 13681 defines a vector with an Asset and three booleans. All three default to 1 per item (properties.xml 2279). The old field name was absent from the checked 117 exports and executable.

The only explicit list in assets.xml (5028) belongs to 149382, Projectile Volcano Main, referenced by RockProjectile and MainProjectile. It has no base. Assets 151959, 149383 and 151960 derive from it. Its first three items allow construction areas only (obsidian land collectables 145364, 152512, 152526), the other three ocean only (145919, 152519, 152527). All six disable spawning on land outside construction areas.

- Projectile reader `0x27857C0` calls `0x2784930` for OnImpact at +0x110. The vector at +0x128 holds eight-byte entries. Reader `0x2784800` binds Object at +0 and SpawnOnOcean, SpawnOnConstructionArea and SpawnOnLandOutsideConstructionArea at +4/+5/+6.
- The impact path calls `0x3BC8B30` at `0x3BC3FC1`. It counts eligible entries, passes 0 and count minus one to a selection helper, then walks matching entries (`0x3BC9140`). It uses one selected GUID. An end iterator or zero GUID exits. Position lookup retries with argument 4 after an empty result. With a position, the GUID and position reach `0x3177650` at `0x3BC9039`. A returned object's optional Lifetime component (402) gets a follow-up call. No volcano GUID or collectable-only gate was evident in this caller.
- **Land caveat.** At `0x3BC8C68` the ocean branch uses impact Y below 0.2. Otherwise a failed spatial lookup exits and success sets the construction flag. The +6 test requires both flags false, a state apparently unreachable on this path. Do not rely on the third flag alone. Zero eligible entries, placement, ownership, downstream type restrictions and ordinary weapon projectiles need runtime verification. The 1800 ownership and building behavior remain unverified here.

### Character notification buttons

The 1800 spelling is `CharacterNotification/ThirdpartyNotificationButtons/Item` (20 opening list tags in assets.xml, example at 2357462). The fields include Command, PreventAutoClose and ActiveCallback. ThirdpartyDefaultCommand is a sibling. Neither the old button stem nor the default command appeared in the 117 XML/Lua search or the installed executable (case-insensitive ASCII and UTF-16LE).

The 117 CharacterNotification template (templates.xml 22115) combines CharacterNotification, BaseNotification and NotificationSubtitle. Compare the embedded notification at assets.xml 230. The reader at `0x2A8F870` agrees with properties-meta.xml 31709. It reads Profile, NotificationTextGroupFemale, NotificationTextFemale, IsInvisible, IsArchivable and RewardList. The old button vector is missing. The generated `rdui/gameobjects/characternotificationpopup.lua` and native registration at `0x15E8FD0` expose BtnClosePrimary and BtnJumpToPrimary. GamePadBtnList does not establish a configurable XML command list. MainNotification has a separate NotificationMainCallbackType choice (dataset 438, None/Corporation/Construction).

For a separate dialog, inspect UnitShowcaseStartMarker 29142 at assets.xml 355420. Its ActionTriggerPopup references CombatShowcasePopup 58114 and supplies `ButtonActions/Item/TextSource`. The Popup asset defines Buttons. Metadata at 6716 and readers `0x2A54440` and `0x2A54130` confirm the input structure. This showcase example leaves runtime availability, command context and callback behavior open. Restoring arbitrary actions inside CharacterNotification would require a new binding or UI path on the available evidence.

## Electricity in PC 3.0.2 (2026-12-30)

Same installed executable, archive manifest, tools and RVA convention as the [impact audit](#projectile-spawns-and-notification-buttons-2026-12-30). Rechecked the executable hash and manifest hashes of the five main config files, German and English texts, generated properties, industrialization, rendering and help declarations. Static evidence only.

**Conclusion.** No XML route to the 1800 electricity network was found. The strongest surviving references are two readable condition fields. Their presence does not establish a producer, a connection check or an effect on buildings.

- **Comparison.** Oil plant 100780 explicitly sets distance 35 (default 25). Heavy factory 1010301 requires industrialization. Steam shipyard 1010521 overrides ElectricityBoost to 0 (default 1). Collected the 35 distinct Name values from 1800 properties-toolone.xml under ConditionIsIndustrialized, ElectricityFeature, Electrifiable, Industrializable, Powerplant, IndustrializableUpgrade and PowerplantUpgrade. Compared exact Name elements in 117 properties-meta.xml and searched the executable for ASCII and UTF-16LE names. Only Powerplant and IndustrializationType survived the combined search. They occur together as the sole choice and dataset (1874, value 0) in datasets.xml 18907 and the generated Lua enum registration at RVA `0x3A79AD0`. Neither supplies a Powerplant property in generated properties.lua.
- **Module count.** See templates.xml 2297, properties-meta.xml 1866 and properties.xml 659. RequiredIndustrialization defaults to Powerplant. None of nine explicit ConditionModuleCount blocks in assets.xml sets either industrialization field. Property reader `0x2ABD9C0` binds RequiresIndustrialization at +0x20 and RequiredIndustrialization at +0x22. The corresponding runtime fields at +0x170 and +0x172 appear in `0x4052D50` and the copy at `0x4053030`. The condition's virtual table at `0x57A0188` provides getters at slots +0x1B8 and +0x1C8. Evaluation at `0x401D060` reads count, percentage, comparison, module type and module restrictions. No direct read of those two fields or call through either getter was found there. Other indirect consumers cannot be ruled out.
- **UI and graphics.** MonumentEventBuilding 3621 uses MissingElectricityDescription at assets.xml 302039. Line ID `-6900805341349775369` describes missing **water** in both languages. Asset 502120 is an icon named Productivity_Electricity. Its GUID occurs only as its own definition among exact element values in assets.xml. Electricity in RenderConditionIDs maps to 30. The generated Lua RenderCondition index is 29. Native name references at `0x24D98D9` and `0x39A1EA6` belong to render conditions. Help labels and lamp filenames also survive.
- **Separate water system.** See [aqueducts and production](#old-names-and-new-systems). Roman oats 2200 also references buff 28480 with FactoryUpgrade/ProductivityUpgrade/Value 50. This establishes a water-related productivity mechanism. Independent networks, reuse of the old electricity simulation and gameplay behavior remain unverified.

## Independent aqueduct networks in PC 3.0.2 (2026-12-30)

**Finding.** The engine distinguishes physical networks and accounts for water per producer. No XML selector for a second commodity was found. A building can have several candidate distributors, but the inspected update keeps one active supply assignment. Duplicating the three building roles does not establish independent water and electricity demand.

**Inputs.** Same installed image and RVA convention as the [impact audit](#projectile-spawns-and-notification-buttons-2026-12-30). Rechecked the executable hash, 42 archive identities (name, size, modification time) and manifest hashes of 20 config and generated script inputs including the main exports, datasets, aqueduct declarations, connector and mesh graph enums. Static inspection only.

### What the building references select

The three main AqueductConnector assets each name a source and distribution building under AqueductSegment. Their higher variants derive from the main assets. All use the Aqueduct mesh graph via templates.xml 9257–9340. The source and distributor templates use ConnectorTypes Aqueduct. The distributors inherit WaterConsumption 10 (9436 and 9543). Each basin supplies 100.

| Family | Main segment | Higher variant | Source | Distributor |
| --- | --- | --- | --- | --- |
| Roman | 19723 | 81354 | 19691 | 19753 |
| Roman Celtic | 29525 | 82038 | 29524 | 29526 |
| Egyptian | 149792 | 149793 | 149791 | 149794 |

These are regional examples. Compatibility between different segment styles in one area has not been tested. MeshGraphType distinguishes Aqueduct, Canal and Sewer. ConnectorType also has distinct entries. None of these declarations registers another aqueduct simulation. ConnectorSourceEgypt in AqueductNodeAssetType is a node variant.

See properties-meta.xml 10934–11000 and following fields. The segment reader at `0x2A624A0` binds AqueductDistributionBuilding and AqueductSourceBuilding at +0x28/+0x2C. The producer reader at `0x2A62080` reads one WaterVolumeSupply. AdditionalEffectOnDistributors is an asset reference with no explicit use found in the main assets. The consumer reader at `0x2A615C0` reads one consumption mode, one amount, a list of effects and a separate UnlockToActivateConsumption field. The list contains buffs, with no source or resource selector. The default mode is None (properties.xml 2677). Roman oats 2200 has optional demand 5 and the Colosseum 3621 has mandatory demand 50.

### Native allocation and consumer state

- Generated properties 357, 358 and 359 identify producer, consumer and distributor. The producer serializer at `0x2C927C0` exposes ConnectedAqueductDistributors (+0x10), MeshGraphNetworkId (+0x28) and TotalUsedWaterSupply (+0x2C). The distributor at `0x2C91B40` has ConnectedProducers (+0x20), ConnectedConsumers (+0x38) and MeshGraphNetworkId (+0x78). Network IDs describe connectivity at runtime. They are absent from the four XML property definitions.
- In `0x2EC03B0`, the producer supply from `0x2C92A50` feeds the available amount. At `0x2EC0B2C` the routine compares consumer demand from `0x2C91330` with supply minus usage, adds accepted demand and writes usage at `0x2EC0C12`. No commodity key appears in that accounting.
- `0x3020B70` writes producer and distributor network IDs at `0x3020E85` and `0x3021042`. The consumer path looks up the consumer in distributor records, collects candidates (+0x38), and writes or clears one selected reference (+0x20, presence flag +0x30) at `0x302139C` onward. Mandatory consumption checks one supply result before updating Pausable at `0x302140A`–`0x3021431`. The generated CPropertyAqueductConsumer binding exposes IsWaterSupplied, IsPausedByPlayer and HasMandatoryWaterSupply.

### Separate effects and test limits

Roman distributor 19753 has PublicServiceEffect 99330 (residential need via buff 68751) and FunctionalEffect 98993 (StreetDistance, targets 151903, health and fire safety via 32354). Egyptian distributor 149794 uses 152165 and 152123 respectively. These targets control effects. They do not demonstrate filtering of water allocation. A separate street-distance productivity effect is a candidate for an electricity bonus without a second capacity budget. Activation and stacking need testing.

For a runtime check, compare isolated and touching segments, then overlap distributor reach without joining the lines. Disable each source in turn and observe consumption, pause state and effects independently on the same target. Repeat after reload. No loader, game, save or multiplayer test was run.

## Source identities and limits

For 117, paths below are relative to the configured Vanilla extract. The five XML files were supplied by `config.rda` and matched the 3.0 manifest. For 1800, use the five corresponding files under `data/config/export/main/asset/` under `anno1800VanillaPath`. 1800 has `properties-toolone.xml` where 117 has `properties-meta.xml`.

| Input | 1800 SHA-256 | 117 SHA-256 |
| --- | --- | --- |
| Assets (`data/base/config/export/assets.xml` in 117) | `08b6cc7023aa1d834f2e6c2042848a3b3e2f13fcc44735a6248f6b6622d42c6a` | `11350fe1da08885635b262f8d0f3cf7c67aec159f6196754ba13cfba4758ea05` |
| Templates (same 117 directory) | `099e887c72f97e3a443944e90d45ea544a3d83dd3dd440bf1e420ed709a187f8` | `42d1cf6520e304c306ea991c8c8d0fdc6e780a810b15f342f3df4722aaaf4e71` |
| Property definitions (same 117 directory) | `bf8b81d19a54ab1e7086bc7d47e0239857335422cec6e299b527ef77d462593b` | `eba34b07c95127aff732b9df8f8461dcf0681b10bea79cf17572f764c53414fc` |
| Property defaults (same 117 directory) | `a9d10e0c450908ab8f7fb15d29852996a912eea536ccda7855f175cfd972c200` | `5eb9f94f8de7268588ca7a605d89e393dc518cff25b113c0dae2409576455b43` |
| Datasets (`data/base/config/game/datasets.xml` in 117) | `814e866f3bd38b271e0aa4fa91a1080e9e64121d54431d98c74d916739c30a48` | `dcb9a864c19823def5d8e3907cc4a7acd5dcd7a17f1cc7f912260dd49793cd75` |

Evidence is limited to source inspection, structural XML queries and package comparison. The original 1800 offline checks retain their own scope. 117 loader output, game and save behavior, and multiplayer are untested.
