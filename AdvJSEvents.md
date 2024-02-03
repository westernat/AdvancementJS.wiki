# AdvJSEvents

## advancement(handler: AdvConfogureEventJS)
Server event

### Fields
- TRIGGER: Trigger
- PREDICATE: Predicate
- CONDITION: Condition
- PROVIDER: Provider

### Methods
- create(rootPath: ResourceLocation): AdvBuilder
- remove(filter: [AdvancementFilter](#AdvancementFilter)): void
- get(id: ResourceLocation): AdvGetter

## lock(handler: AdvLockEventJS)
Server event

### Methods
- result(toLock: ItemPredicate, lockBy: ResourceLocarion): void
- result(toLock: Ingredient, lockBy: ResourceLocation): void
- interact(toLock: Block, lockBy: ResourceLocation): void

## trigger(handler: TriggerRegistryEventJS)
Startup event

### Methods
- create(id: ResourceLocation): void

## revelation(handler: ClientAdvancementEventJS)
Client event

### Methods
- onFlush(callback: AdvancementCallback): void

# AdvancementCallback
(done: Set\<ResourceLocation\>, removed: Set\<ResourceLocation\>, isFirst: boolean) => {}

# AdvancementFilter