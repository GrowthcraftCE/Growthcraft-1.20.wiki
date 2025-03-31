
| Icon | Meaning | Notes |
| :--- | :--- | :--- |
| ⚪ | ToDo | On the testing backlog. |
| 🟢 | Passed | Completes as expected. |
| 🔴 | Failed | Did not complete as expected, link to bug issue. |
| ⚡ | In Progress | Currently testing / waiting on test to complete. |

## World Gen
| Test Case |
| :--- |
| 🟢 Salt Ore |

## Loot Tables
| Test Case | Block Harvest (Chance) |
| :--- | :--- |
| 🟢 Salt (2 to 5) | Salt Ore (100% Qty Random) |
| ⚪ Stomach (1) | Cow (5%) |
| ⚪ Brewer's Yeast (1) | Grass (10%) |
| ⚪ Bayanus Yeast (1) | Grass (10%) |
| ⚪ Lager Yeast (1) | Snow (10%) |
| ⚪ Ehtereal Yeast (1) | Chorus Flower (20%) |
| ⚪ Purple Grape Seeds (1) | Grass (10%) |
| ⚪ Red Grape Seeds (1) | Grass (10%) |
| ⚪ White Grape Seeds (1) | Grass (10%) |
| ⚪ Thistle Seeds (1) | Grass (15%) |
| ⚪ Hops Seeds (1) | Grass (7%) |
| ⚪ Rice Seeds (1) | Grass, Tall Grass (0.5%) |
| ⚪ Rice Seeds (1) | Swamp/River Biomes - Grass, Tall Grass (30% Replace, 55% Void) |

## Crafting Recipes (2x2)
| Test Case | Recipe Type | Recipe |
| :--- | :--- | :--- |
| 🟢 Ricotta Cheese (1) | Shapeless | Bowl (1), Ricotta Cheese Curds (Drained) (2) |

## Crafting Recipes (3x3)
| Test Case | Recipe Type | Recipe |
| :--- | :--- | :--- |
| ⚪ Salt Block (1) | Shapeless | Salt (9) |
| ⚪ Salt (9) | Shapeless | Salt Block (1) |
| ⚪ Grain (4) | Shapeless | Wheat (4) |

## Stonecutting Recipes
| Test Case | 
| :--- |
| ⚪ - |

## Roaster
| Test Case | Heat Source | Roast Level | Slot0 | 
| :--- | :--- | :--- | :--- |
| 🟢 Steak (1) | Magma Block | 1 | Raw Beef (1) |
| 🟢 Cooked Chicken (1) | Magma Block | 1 | Raw Chicken (1) |
| 🟢 Cooked Salmon (1) | Magma Block | 1 | Raw Salmon (1) |
| 🟢 Cooked Porkchop  (1) | Magma Block | 1 | Raw Porkchop (1) |
| 🟢 Cooked Cod (1) | Magma Block | 1 | Raw Cod (1) |
| 🟢 Cooked Mutton (1) | Magma Block | 1 | Raw Mutton (1) |
| 🟢 Cooked Rabbit (1) | Magma Block | 1 | Raw Rabbit (1) |
| 🟢 Pale Golden Roasted Grain (1) | Magma Block | 1 | Grain (1) |
| 🟢 Golden Roasted Grain (1) | Magma Block | 2 | Grain (1) |
| 🟢 Amber Roasted Grain (1) | Magma Block | 3 | Grain (1) |
| 🟢 Deep Amber Roasted Grain (1) | Magma Block | 4 | Grain (1) |
| 🟢 Copper Roasted Grain (1) | Magma Block | 5 | Grain (1) |
| 🟢 Deep Copper Roasted Grain (1) | Magma Block | 6 | Grain (1) |
| 🟢 Brown Roasted Grain (1) | Magma Block | 7 | Grain (1) |
| 🟢 Dark Roasted Grain (1) | Magma Block | 8 | Grain (1) |

## Brew Kettle
| Test Case | Lid | Heat | Fluid0 | Slot0 |
| :--- | --- | --- | --- | --- |
| 🟢 Rennet Fluid (1b) | Open | Magma Block | Water (1b) | Thistle (8) | 
| 🟢 Rennet Fluid (1b) | Open | Magma Block | Water (1b) | Red Mushroom (4) |
| 🟢 Rennet Fluid (1b) | Open | Magma Block | Water (1b) | Brown Mushroom (4) |
| 🟢 Rennet Fluid (1b) | Open | Magma Block | Water (1b) | Stomach (1) |


## Fruit Press

## Fermenter

## Pancheon
| Test Case | Fluid0 |
| :--- | --- |
| 🟢 Skim Milk (1b), Cream (1b) | Milk (2b) |

## Culture Jar
| Test Case | Heat Source | Fluid0 | Slot0 |
| :--- | :--- | :--- | :--- |
| 🟢 Starter Culture (1) | Magma Block (2 blocks away) | Milk (1b) | - |
| ⚪ Seishu Yeast (1) | Magma Block (2 blocks away) | Rice Water (1b) | - |
| 🟢 Starter Culture (4) | Magma Block (2 blocks away) | Skim Milk (1b) | Starter Culture (1) |
| ⚪ Bayanus Yeast (4) | Magma Block (2 blocks away) | Red Grape Juice (1b) | Bayanus Yeast (1) |
| ⚪ Bayanus Yeast (4) | Magma Block (2 blocks away) | Purple Grape Juice (1b) | Bayanus Yeast (1) |
| ⚪ Bayanus Yeast (4) | Magma Block (2 blocks away) | White Grape Juice (1b) | Bayanus Yeast (1) |
| ⚪ Brewer's Yeast (4) | Magma Block (2 blocks away) | Wort (1b) | Brewer's Yeast (1) |
| ⚪ Ethereal Yeast (4) | Magma Block (2 blocks away) | Wort (1b) | Ethereal Yeast (1) |
| ⚪ Seishu Yeast (4) | Magma Block (2 blocks away) | Rice Water (1b) | Seishu Yeast (1) |
| ⚪ Lager Yeast (4) | Magma Block (2 blocks away) | Wort (1b) | Lager Yeast (1) |

## Mixing Vat
| Test Case | Heat | Slot0 | Slot1 | Slot2 | Fluid0 | Fluid1 | Activator |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 🟢 Cultured Milk (4b), Whey (1b) | Magma Block | Starter Culture | - | - | Milk (4b) | Rennet (1b) | Stick |
| 🟢 Appenzeller Cheese Curds (1) | Magma Block | Salt | Purple Grapes (1) | Bayanus Yeast (1) | Cultured Milk (4b) | Rennet (1b) | Wooden Sword |
| 🟢 Appenzeller Cheese Curds (1) | Magma Block | Salt | Red Grapes (1) | Bayanus Yeast (1) | Cultured Milk (4b) | Rennet (1b) | Wooden Sword |
| 🟢 Appenzeller Cheese Curds (1) | Magma Block | Salt | White Grapes (1) | Bayanus Yeast (1) | Cultured Milk (4b) | Rennet (1b) | Wooden Sword |
| 🟢 Asiago Cheese Curds (1) | Magma Block | Salt | Salt | Yellow Dye | Cultured Milk (4b) | Rennet (1b) | Wooden Sword |
| 🟢 Casu Marzu Cheese Curds (1) | Magma Block | Salt | Rotten Flesh | - | Cultured Milk (4b) | Rennet (1b) | Wooden Sword |
| 🟢 Cheddar Curds | Magma Block | Salt | Oranged Dye | - | Cultured Milk (4b) | Rennet (1b) | Wooden Sword | 
| 🟢 Emmentaler Cheese Curds (1) | Magma Block | Salt | Wheat (1) | - | Cultured Milk (4b) | Rennet (1b) | Wooden Sword |
| 🟢 Gorgonzola Cheese Curds (1) | Magma Block | Salt | Purple Grapes (1) | - | Cultured Milk (4b) | Rennet (1b) | Wooden Sword |
| 🟢 Gorgonzola Cheese Curds (1) | Magma Block | Salt | Red Grapes (1) | - | Cultured Milk (4b) | Rennet (1b) | Wooden Sword |
| 🟢 Gorgonzola Cheese Curds (1) | Magma Block | Salt | White Grapes (1) | - | Cultured Milk (4b) | Rennet (1b) | Wooden Sword |
| 🟢 Gouda Cheese Curds (1) | Magma Block | Salt | Gray Dye | - | Cultured Milk (4b) | Rennet (1b) | Wooden Sword |
| 🟢 Monterey Cheese Curds (1) | Magma Block | Salt | Red Dye | - | Cultured Milk (4b) | Rennet (1b) | Wooden Sword |
| 🟢 Parmesan Cheese Curds (1) | Magma Block | Salt | White Dye | - | Cultured Milk (4b) | Rennet (1b) | Wooden Sword |
| 🟢 Provolone Cheese Curds (1) | Magma Block | Salt | Yellow Dye | - | Cultured Milk (4b) | Rennet (1b) | Wooden Sword |
| 🟢 Ricotta Cheese Curds (1) | Magma Block | Starter Culture | - | - | Whey (4b) | - | Wooden Sword |

## Churn

## Hanging Curds
| Test | Hanging | Harvest Tool |
| :--- | :--- | :--- |
| 🟢 Appenzeller Cheese Curds (Drained) | Appenzeller Cheese Curds | No Tool |
| 🟢 Asiago Cheese Curds (Drained) | Asiago Cheese Curds | No Tool |
| 🟢 Cazu Marzu Cheese Curds (Drained) | Cazu Marzu Cheese Curds | No Tool |
| 🟢 Cheddar Cheese Curds (Drained) | Cheddar Cheese Curds | No Tool |
| 🟢 Emmentaler Cheese Curds (Drained) | Emmentaler Cheese Curds | No Tool |
| 🟢 Gorgonzola Cheese Curds (Drained) | Gorgonzola Cheese Curds | No Tool |
| 🟢 Gouda Cheese Curds (Drained) | Gouda Cheese Curds | No Tool |
| 🟢 Monterey Cheese Curds (Drained) | Monterey Cheese Curds | No Tool |
| 🟢 Parmesan Cheese Curds (Drained) | Parmesan Cheese Curds | No Tool |
| 🟢 Provolone Cheese Curds (Drained) | Provolone Cheese Curds | No Tool |
| 🟢 Ricotta Cheese Curds (Drained) | Ricotta Cheese Curds | No Tool |

## Cheese Press
| Test Case | Slot0 | Tool |
| :--- | :--- | :--- |
| 🟢 Appenzeller Cheese (1) | Appenzeller Cheese Curds (Drained) (1) | Wrench |
| 🟢 Asiago Cheese (1) | Asiago Cheese Curds (Drained) (1) | Wrench |
| 🟢 Casu Marzu Cheese (1) | Casu Marzu Cheese Curds (Drained) (1) | Wrench |
| 🟢 Cheddar Cheese (1) | Cheddar Cheese Curds (Drained) (1) | Wrench |
| 🟢 Emmentaler Cheese (1) | Emmentaler Cheese Curds (Drained) (1) | Wrench |
| ⚪⚡Gorgonzola Cheese (1) | Gorgonzola Cheese Curds (Drained) (1) | Wrench |
| 🟢 Gouda Cheese (1) | Gouda Cheese Curds (Drained) (1) | Wrench |
| 🟢 Monterey Cheese (1) | Monterey Cheese Curds (Drained) (1) | Wrench |
| 🟢 Parmesan Cheese (1) | Parmesan Cheese Curds (Drained) (1) | Wrench |
| 🟢 Provolone Cheese (1) | Provolone Cheese Curds (Drained) (1) | Wrench |

## Cheese Waxing
| Test Case | Cheese Block (Placed) | Wax Applied |
| :--- | :--- | :--- |
| 🟢 Waxed Cheddar Cheese (1) | Cheddar Cheese | Beeswax (Red) |
| 🟢 Waxed Gouda Cheese (1) | Gouda Cheese | Beeswax |
| 🟢 Waxed Monterey Cheese (1) | Monterey Cheese | Beeswax (Black)
| 🟢 Waxed Provolone Cheese (1) | Provolone Cheese | Beeswax (White)

## Cheese Aging
| Test Case | Cheese Block (Placed) |
| :--- | :--- |
| ⚪⚡ Aged Appenzeller Cheese (1) | Appenzeller Cheese |
| 🟢 Aged Asiago Cheese (1) | Asiago Cheese |
| ⚪ Aged Casu Marzu Cheese (1) | Casu Marzu Cheese |
| 🟢 Aged Cheddar Cheese (1) | Waxed Cheddar Cheese  |
| ⚪⚡ Aged Emmentaler Cheese (1) | Emmentaler Cheese  |
| ⚪ Aged Gorgonzola Cheese (1) | Gorgonzola Cheese  |
| ⚪⚡Aged Gouda Cheese (1) | Waxed Gouda Cheese  |
| ⚪⚡ Aged Monterey Cheese (1) | Waxed Monterey Cheese  |
| ⚪⚡ Aged Parmesan Cheese (1) | Parmesan Cheese |
| ⚪⚡ Aged Provolone Cheese (1) | Waxed Provolone Cheese  |

## Knife
| Test Case | Placed Block |
| :--- | :--- |
| ⚪ Appenzeller Cheese Slice (4) | Aged Appenzeller Cheese (1) |
| ⚪ Appenzeller Cheese Slice (8) | Aged Appenzeller Cheese (2) |
| 🟢 Asiago Cheese Slice (4) | Aged Asiago Cheese (1) |
| ⚪ Asiago Cheese Slice (8) | Aged Asiago Cheese (2) |
| ⚪ Casu Marzu Cheese Slice (4) | Aged Casu Marzu Cheese (1) |
| ⚪ Casu Marzu Cheese Slice (8) | Aged Casu Marzu Cheese (2) |
| 🟢 Cheddar Cheese Slice (4) | Aged Cheddar Cheese (1) |
| 🟢 Cheddar Cheese Slice (8) | Aged Cheddar Cheese (2) |
| ⚪ Emmentaler Cheese Slice (4) | Aged Emmentaler Cheese (1)  |
| ⚪ Emmentaler Cheese Slice (8) | Aged Emmentaler Cheese (2)  |
| ⚪ Gorgonzola Cheese Slice (4) | Aged Gorgonzola Cheese (1) |
| ⚪ Gorgonzola Cheese Slice (8) | Aged Gorgonzola Cheese (2) |
| ⚪ Gouda Cheese Slice (4) | Aged Gouda Cheese (1) |
| ⚪ Gouda Cheese Slice (8) | Aged Gouda Cheese (2) |
| ⚪ Monterey Cheese Slice (4) | Aged Monterey Cheese (1) |
| ⚪ Monterey Cheese Slice (8) | Aged Monterey Cheese (2) |
| ⚪ Parmesan Cheese Slice (4) | Aged Parmesan Cheese (1) |
| ⚪ Parmesan Cheese Slice (8) | Aged Parmesan Cheese (2) |
| ⚪ Provolone Cheese Slice (4) | Aged Provolone Cheese (1) |
| ⚪ Provolone Cheese Slice (8) | Aged Provolone Cheese (2) |






