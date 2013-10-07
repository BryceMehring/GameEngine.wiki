1. Each plugin must inherit from the interface: `IGameState`
2. Each plugin must export `IPlugin* CreatePlugin()` which must return an allocated instance of the plugin
3. To load the plugin, pass the new state string(the filename of the DLL without the extension) to `void Game::SetNextState(const std::string& state)`
4. Next frame, the current state will be deleted, and the next state will be initialized.

==========

In the root directory of the game plugin there should be a folder called plugin:

`plugin/GameName/`

`GameName.r` should be within this directory

Within this directory should be the games resource file and all of the resources used by the game.