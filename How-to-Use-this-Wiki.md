# Project Preparation

Before you start, you need to have picked the board you want to make! That means mostly picking between AA and Li-ion batteries. The components required for each board vary slightly, so you should click through to the corresponding Readmes linked in the table below to get the parts list you'll need. You will have to order them from parts distributors - I link mostly Digikey, but other sites like Mouser work as well.

Here's a breakdown of the differences between each board:

| Board Number                                                          | Battery Type | Main Converter | Idle Consumption | Approx. Battery Energy |
| ----------------------------------------------------------------------------------------------------- | ----------- | -------- | ------ | ------- |
| [AGBM-CPU-01](https://github.com/MouseBiteLabs/Game-Boy-Enhance/tree/main/AGBM-01%20(AA%20Batteries)) | AA          | LTC3527  | 170 mW | 6.24 Wh |
| [AGBM-CPU-02](https://github.com/MouseBiteLabs/Game-Boy-Enhance/tree/main/AGBM-02%20(AA%20Batteries)) | AA          | TPS63802 | ?      | 6.24 Wh |
| [AGBM-CPU-11](https://github.com/MouseBiteLabs/Game-Boy-Enhance/tree/main/AGBM-11%20(Lithium-ion))    | Lithium-ion | LTC3527  | 160 mW | 5.37 Wh |
| [AGBM-CPU-12](https://github.com/MouseBiteLabs/Game-Boy-Enhance/tree/main/AGBM-12%20(Lithium-ion))    | Lithium-ion | TPS63802 | ?      | 5.37 Wh |

*Note: At the time of writing, only the AGBM-01 and AGBM-11 is completed.*

My personal recommendation? Go with AAs. For the maximum battery size that fits in the GBA shell, the battery life you get out of it compared to AAs is roughly 1 to 2 hours less. You also need to cut the shell to use a Li-ion battery so you can put in a USB-C charging port. And, well, li-ion batteries can puff up and explode!

The differences between the converters are minimal. The LTC chip is more convenient because you only need to solder one of them on (compared to two TPS chips), but the TPS chip is usually in stock more often. So you should check the parts website you're ordering from before picking a board to make sure your part is available.

# Procedure

**Step 1**: Before you start, you should review the [[Recommended Equipment]] page to make sure you have everything you'll need to complete this project.

**Step 2**: Make sure you've gathered all of the [[Required Parts]] for your Game Boy.

**Step 3**: If you plan to add any mods, review the [[Mod Compatibility]] page to make sure you can use it.

**Step 4**: This is where the magic happens - for your given AGBM-xx board, open the corresponding build/test instructions page linked on the side bar, and follow the guide.

- [AGBM-01](https://github.com/MouseBiteLabs/Game-Boy-Enhance/wiki/AGBM-01-%28AA%29-Build-Test-Order)
- [AGBM-02](https://github.com/MouseBiteLabs/Game-Boy-Enhance/wiki/AGBM-02-%28AA%29-Build-Test-Order)
- [AGBM-11](https://github.com/MouseBiteLabs/Game-Boy-Enhance/wiki/AGBM-11-%28LiPo%29-Build-Test-Order)
- [AGBM-12](https://github.com/MouseBiteLabs/Game-Boy-Enhance/wiki/AGBM-12-%28LiPo%29-Build-Test-Order)

If you're making a build with a lithium-ion battery, check out the [[Shell Cuts (for LiPo)]] and [[LiPo Wire Preparation]] pages as well.

**Step 5**: After you've assembled the circuit board, read the [[Feature Configurations]] page for configuring your board, and finish assembling the entire system.