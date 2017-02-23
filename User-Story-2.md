# The Card: 
As a user, I would like a stealth feature for ships, so that the scan function doesn't detect the presence of ships with stealth capabilities.
# The Conversation:
1) Stealth capabilities will be given to the submarine and battleship ship types.

2) The scan feature will be modified to ignore submarines and battleships.

3) The scan feature must still function for all other ship types.

# The Confirmation:
1) Verify battleship is not picked up by the scan feature. Test: locate the battleship, and then scan a tile next to it. This will confirm that the battleship's stealth is working. The test will fail if the battleship is detected by the scan feature.

2) Verify submarine is not picked up by the scan feature. Test: locate the submarine, and then scan a tile next to it. This will confirm that the submarines' stealth is working. The test will fail if the submarine is detected by the scan feature.

3) Verify other ships are picked up by the scan feature. Test: scan areas known not to contain the battleship or submarine. This will confirm (eventually) that the scan feature still works for other ships. The scan will fail if the scan feature doesn't detect any other ships on the board.
