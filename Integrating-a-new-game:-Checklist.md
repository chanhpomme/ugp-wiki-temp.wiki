Full Documentation: https://github.com/VoodooTeam/Unity-Gaming-Platform/wiki/Integrating-a-new-game:-Full-Documentation

***

* Get the source from the [GP-Games Google Drive Folder](https://drive.google.com/drive/folders/0AFndmxQbxQ4DUk9PV) or from the repository with the last active production branch
* Open the game in its original version of Unity
* Check everything works fine
* [Upgrade the project to use the same version as the Unity Gaming Platform project](https://github.com/VoodooTeam/Unity-Gaming-Platform/wiki/Integrating-a-new-game:-Full-Documentation#open-the-new-game-in-its-own-unity-instance) (currently **2019.4.13f1**)
* Check that the AssetSerialization Mode is set to "Force Text" in `Project Settings > Editor > Asset Serialization > Mode`
* [Delete the VoodooSauce and other unnecessary plugins](https://github.com/VoodooTeam/Unity-Gaming-Platform/wiki/Integrating-a-new-game:-Full-Documentation#delete-the-voodoosauce-and-other-unnecessary-plugins)
* Fix the scripts now that the VoodooSauce has been removed
* [Prepare the folder structure](https://github.com/VoodooTeam/Unity-Gaming-Platform/wiki/Integrating-a-new-game:-Full-Documentation#prepare-the-folder-structure) <br/>
 `_GameName` <br/>
  `_Project` (drag everything we need in `Assets` inside this folder) <br/>
  `_ProjectSettings` (drag the ProjectSettings we need inside this folder)
* [Regenerate GUIDs of assets when necessary](https://github.com/VoodooTeam/Unity-Gaming-Platform/wiki/Integrating-a-new-game:-Full-Documentation#regenerate-guids)
* Copy the `_GameName` folder to the Unity Gaming Platform project
* [Embed the new game code into Assembly Definitions](https://github.com/VoodooTeam/Unity-Gaming-Platform/wiki/Integrating-a-new-game:-Full-Documentation#embed-the-new-game-code-into-assembly-definitions)
* [Move Editor folders into a unique Editor folder](https://github.com/VoodooTeam/Unity-Gaming-Platform/wiki/Integrating-a-new-game%3A-Full-Documentation/#move-the-editor-code-to-a-unique-editor-folder)
* [Create a new ProjectSettingsData](https://github.com/VoodooTeam/Unity-Gaming-Platform/wiki/Integrating-a-new-game%3A-Full-Documentation/#create-a-new-projectsettingsdata-for-the-new-game)
* [Create a new Addressable Group](https://github.com/VoodooTeam/Unity-Gaming-Platform/wiki/Integrating-a-new-game%3A-Full-Documentation/#create-a-new-addressable-group-and-modify-the-game-to-use-addressable-scenes)
* [Modify the code to use Gaming Platform API](https://github.com/VoodooTeam/Unity-Gaming-Platform/wiki/Integrating-a-new-game%3A-Full-Documentation/#convert-the-game-to-be-gaming-platform-ready)
* [Optimize the game](https://github.com/VoodooTeam/Unity-Gaming-Platform/wiki/Integrating-a-new-game%3A-Full-Documentation/#optimize-the-game-resources-and-loading-time)
* [Use safe area for UI](https://github.com/VoodooTeam/Unity-Gaming-Platform/wiki/Integrating-a-new-game:-Full-Documentation#integrate-ui-safe-area)
* [Integrate the proxy methods and events](https://github.com/VoodooTeam/Unity-Gaming-Platform/wiki/Integrating-a-new-game:-Full-Documentation#integrate-proxy-events)
* [Fix bad C# event management and miss-used singletons](https://github.com/VoodooTeam/Unity-Gaming-Platform/wiki/Integrating-a-new-game%3A-Full-Documentation/#fix-bad-c-event-management-and-miss-used-singletons)
* [Obscure sensible variables](https://github.com/VoodooTeam/Unity-Gaming-Platform/wiki/Integrating-a-new-game:-Full-Documentation#obscure-sensible-variables)