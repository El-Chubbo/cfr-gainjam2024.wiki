This page is for documenting the file layout of the project and what each script does. This is still a work in progress.

# Important Scripts

### player_movement.gd

This large script is for the majority of the player behavior. It includes the player's controls, their stats, and their abilities. It's used in cirana_player.tscn.

### game_logic.gd

This script is marked as global and is always loaded. It handles the turn system, loading different scenes, and global signals.