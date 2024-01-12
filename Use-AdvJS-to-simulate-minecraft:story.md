```js
ServerEvents.advancement(event => {
    const {BOUNDS, PREDICATE, TRIGGER} = event;

    const root = event
        .create("advjs:story")
        .display(builder => {
            builder.setIcon("grass_block")
            builder.setTitle(Text.translate("advancements.story.root.title"))
            builder.setDescription(Text.translate("advancements.story.root.description"))
            builder.setBackground("textures/gui/advancements/backgrounds/stone.png")
            builder.setShowToast(false)
            builder.setAnnounceToChat(false)
        })
        .criteria(builder =>
            builder.add("crafting_table", TRIGGER.inventoryChange(builder =>
                builder.setItems("crafting_table"))));

    const mine_stone = root
        .addChild("mine_stone", builder => {
            builder
                .display(builder => {
                    builder.setIcon("wooden_pickaxe")
                    builder.setTitle(Text.translate("advancements.story.mine_stone.title"))
                    builder.setDescription(Text.translate("advancements.story.mine_stone.description"))
                })
                .criteria(builder =>
                    builder.add("get_stone", TRIGGER.inventoryChange(builder =>
                        builder.setItems("#minecraft:stone_tool_materials"))))
        });

    const upgrade_tools = mine_stone
        .addChild("upgrade_tools", builder => {
            builder
                .display(builder => {
                    builder.setIcon("stone_pickaxe")
                    builder.setTitle(Text.translate("advancements.story.upgrade_tools.title"))
                    builder.setDescription(Text.translate("advancements.story.upgrade_tools.description"))
                })
                .criteria(builder =>
                    builder.add("stone_pickaxe", TRIGGER.inventoryChange(builder =>
                        builder.setItems("stone_pickaxe"))))
        });

    const smelt_iron = upgrade_tools
        .addChild("smelt_iron", builder => {
            builder
                .display(builder => {
                    builder.setIcon("iron_ingot")
                    builder.setTitle(Text.translate("advancements.story.smelt_iron.title"))
                    builder.setDescription(Text.translate("advancements.story.smelt_iron.description"))
                })
                .criteria(builder =>
                    builder.add("iron", TRIGGER.inventoryChange(builder =>
                        builder.setItems("iron_ingot"))))
        });

    const iron_tools = smelt_iron
        .addChild("iron_tools", builder => {
            builder
                .display(builder => {
                    builder.setIcon("iron_pickaxe")
                    builder.setTitle(Text.translate("advancements.story.iron_tools.title"))
                    builder.setDescription(Text.translate("advancements.story.iron_tools.description"))
                })
                .criteria(builder =>
                    builder.add("iron_pickaxe", TRIGGER.inventoryChange(builder =>
                        builder.setItems("iron_pickaxe"))))
        });

    const mine_diamond = iron_tools
        .addChild("mine_diamond", builder => {
            builder
                .display(builder => {
                    builder.setIcon("diamond")
                    builder.setTitle(Text.translate("advancements.story.mine_diamond.title"))
                    builder.setDescription(Text.translate("advancements.story.mine_diamond.description"))
                })
                .criteria(builder =>
                    builder.add("diamond", TRIGGER.inventoryChange(builder =>
                        builder.setItems("diamond"))))
        });

    const lava_bucket = smelt_iron
        .addChild("lava_bucket", builder => {
            builder
                .display(builder => {
                    builder.setIcon("lava_bucket")
                    builder.setTitle(Text.translate("advancements.story.lava_bucket.title"))
                    builder.setDescription(Text.translate("advancements.story.lava_bucket.description"))
                })
                .criteria(builder =>
                    builder.add("lava_bucket", TRIGGER.inventoryChange(builder =>
                        builder.setItems("lava_bucket"))))
        });

    const obtain_armor = smelt_iron
        .addChild("obtain_armor", builder => {
            builder
                .display(builder => {
                    builder.setIcon("iron_chestplate")
                    builder.setTitle(Text.translate("advancements.story.obtain_armor.title"))
                    builder.setDescription(Text.translate("advancements.story.obtain_armor.description"))
                })
                .criteria(builder => {
                    builder.setStrategy(RequirementsStrategy.OR)
                    builder.add("iron_helmet", TRIGGER.inventoryChange(builder =>
                        builder.setItems("iron_helmet")))
                    builder.add("iron_chestplate", TRIGGER.inventoryChange(builder =>
                        builder.setItems("iron_chestplate")))
                    builder.add("iron_leggings", TRIGGER.inventoryChange(builder =>
                        builder.setItems("iron_leggings")))
                    builder.add("iron_boots", TRIGGER.inventoryChange(builder =>
                        builder.setItems("iron_boots")))
                })
        });

    const enchant_item = mine_diamond
        .addChild("enchant_item", builder => {
            builder
                .display(builder => {
                    builder.setIcon("enchanted_book")
                    builder.setTitle(Text.translate("advancements.story.enchant_item.title"))
                    builder.setDescription(Text.translate("advancements.story.enchant_item.description"))
                })
                .criteria(builder =>
                    builder.add("enchanted_item", TRIGGER.enchantedItem(builder => {})))
        });

    const form_obsidian = lava_bucket
        .addChild("form_obsidian", builder => {
            builder
                .display(builder => {
                    builder.setIcon("obsidian")
                    builder.setTitle(Text.translate("advancements.story.form_obsidian.title"))
                    builder.setDescription(Text.translate("advancements.story.form_obsidian.description"))
                })
                .criteria(builder =>
                    builder.add("obsidian", TRIGGER.inventoryChange(builder =>
                        builder.setItems("obsidian"))))
        })

    const deflect_arrow = obtain_armor
        .addChild("deflect_arrow", builder => {
            builder
                .display(builder => {
                    builder.setIcon("shield")
                    builder.setTitle(Text.translate("advancements.story.deflect_arrow.title"))
                    builder.setDescription(Text.translate("advancements.story.deflect_arrow.description"))
                })
                .criteria(builder =>
                    builder.add("deflected_projectile", TRIGGER.entityHurtPlayer(builder =>
                        builder.setDamage(PREDICATE.damage(builder => {
                            builder.type(PREDICATE.damageSource(builder =>
                                builder.tag("is_projectile", true)
                            ))
                            builder.blocked(true)
                        }))
                    ))
                )
        });

    const shiny_gear = mine_diamond
        .addChild("shiny_gear", builder => {
            builder
                .display(builder => {
                    builder.setIcon("diamond_chestplate")
                    builder.setTitle(Text.translate("advancements.story.shiny_gear.title"))
                    builder.setDescription(Text.translate("advancements.story.shiny_gear.description"))
                })
                .criteria(builder => {
                    builder.setStrategy(RequirementsStrategy.OR)
                    builder.add("diamond_helmet", TRIGGER.inventoryChange(builder =>
                        builder.setItems("diamond_helmet")))
                    builder.add("diamond_chestplate", TRIGGER.inventoryChange(builder =>
                        builder.setItems("diamond_chestplate")))
                    builder.add("diamond_leggings", TRIGGER.inventoryChange(builder =>
                        builder.setItems("diamond_leggings")))
                    builder.add("diamond_boots", TRIGGER.inventoryChange(builder =>
                        builder.setItems("diamond_boots")))
                })
        });

    const enter_the_nether = form_obsidian
        .addChild("enter_the_nether", builder => {
            builder
                .display(builder => {
                    builder.setIcon("flint_and_steel")
                    builder.setTitle(Text.translate("advancements.story.enter_the_nether.title"))
                    builder.setDescription(Text.translate("advancements.story.enter_the_nether.description"))
                })
                .criteria(builder =>
                    builder.add("entered_nether", TRIGGER.changedDimension(builder =>
                        builder.setTo("the_nether"))))
        });

    const cure_zombie_villager = enter_the_nether
        .addChild("cure_zombie_villager", builder => {
            builder
                .display(builder => {
                    builder.setIcon("golden_apple")
                    builder.setTitle(Text.translate("advancements.story.cure_zombie_villager.title"))
                    builder.setDescription(Text.translate("advancements.story.cure_zombie_villager.description"))
                    builder.setFrameType(FrameType.GOAL)
                })
                .criteria(builder =>
                    builder.add("cured_zombie", TRIGGER.curedZombieVillager(builder => {})))
        });

    const follow_ender_eye = enter_the_nether
        .addChild("follow_ender_eye", builder => {
            builder
                .display(builder => {
                    builder.setIcon("ender_eye")
                    builder.setTitle(Text.translate("advancements.story.follow_ender_eye.title"))
                    builder.setDescription(Text.translate("advancements.story.follow_ender_eye.description"))
                })
                .criteria(builder =>
                    builder.add("in_stronghold", TRIGGER.location(builder =>
                        builder.setLocation(builder =>
                            builder.setStructure("stronghold")
                        )
                    ))
                )
        });

    follow_ender_eye
        .addChild("enter_the_end", builder => {
            builder
                .display(builder => {
                    builder.setIcon("end_stone")
                    builder.setTitle(Text.translate("advancements.story.enter_the_end.title"))
                    builder.setDescription(Text.translate("advancements.story.enter_the_end.description"))
                })
                .criteria(builder =>
                    builder.add("entered_end", TRIGGER.changedDimension(builder =>
                        builder.setTo("the_end"))))
        });
})
```