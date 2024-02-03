# AdvJSEvents

## advancement(handler: AdvConfogureEventJS)
Server event

> ### Fields
> - TRIGGER: Trigger
> - PREDICATE: Predicate
> - CONDITION: Condition
> - PROVIDER: Provider

> ### Methods
>> ```create(rootPath: ResourceLocation): AdvBuilder```  
>> Create a new advancement root
>> - rootPath: the root path you wanna save to
>
>> ```remove(filter: ```[AdvancementFilter](https://github.com/westernat/AdvancementJS/wiki/AdvancementFilter)```): void```  
>> It will automatically remove all of its children.
>> - filter: filter the advancement you wanna remove
>
>> ```get(path: ResourceLocation): AdvGetter```  
>> Get an exist advancement to modify.
>> - path: the advancement's id

## lock(handler: AdvLockEventJS)
Server event

> ### Methods
>> ```result(toLock: ItemPredicate | Ingredient, lockBy: ResourceLocarion): void```  
>> Lock recipe by advancement. It will only deny player take the result from GUI.  
>> - toLock: the item denied
>> - lockBy: the advancement's id
>
>> ```interact(toLock: Block, lockBy: ResourceLocation): void```  
>> Deny player interact with specific block by advancement
>> - toLock: the block denied
>> - lockBy: the advancement's id

## trigger(handler: TriggerRegistryEventJS)
Startup event

> ### Methods
>> ```create(id: ResourceLocation): CustomTriggerBuilder```
>> - id: the trigger's id

## revelation(handler: ClientAdvancementEventJS)
Client event

> ### Methods
>> ```onFlush(callback: ```[AdvancementCallback](https://github.com/westernat/AdvancementJS/wiki/AdvancementCallback)```): void```  
>> Triggered when the client instance get's synched an advancement package.
>> - callback: the advancement callback
>
>> ```hasDone(id: ResourceLocation): boolean```
>> - id: the advancement's id
>
>> ```isBlockCloaked(block: Block): boolean```
>> - block: the cloaked block
>
>> ```isBlockStateCloaked(blockState: BlockState): boolean```
>> - blockState: the cloaked block state
>
>> ```isItemCloaked(item: Item): boolean```
>> - item: the cloaked item
>
>> ```getBlockStateCloakTarget(blockState: BlockState): BlockState```
>> - blockState: the cloaked block state
>
>> ```getItemCloakTarget(item: Item): Item```
>> - item: the cloaked item