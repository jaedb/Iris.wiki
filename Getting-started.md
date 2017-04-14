### What is Iris?
Iris is a frontend for the Mopidy music server. The purpose of Iris is to pull together a variety of music sources and present them in an extremely functional and user-friendly experience. The primary music source (at this time) is Spotify, provided by the Mopidy-Spotify backend.

## Installing
### Requirements
- [Mopidy](https://docs.mopidy.com/en/latest/installation/)
- [Mopidy-Spotify](https://github.com/mopidy/mopidy-spotify)
- [Mopidy-Local-SQLite](https://github.com/mopidy/mopidy-local-sqlite) (recommended)

### Installation
1. Install Iris `sudo pip install Mopidy-Iris`
2. Start Mopidy `mopidy`
3. Open your Mopidy URL (eg `http://localhost:6680`) and click _Iris_
4. For the best experience, login to Spotify in the _Settings_ page
5. Welcome to Iris!


## Upgrading
You can upgrade from Iris under _Settings_ > _Upgrade_. This is in beta, and you will need to restart Mopidy for the upgrade to complete. Alternatively run `sudo pip install --upgrade Mopidy-Iris`.

If you're experiencing dependency issues, try installing without dependencies `sudo pip install --upgrade --no-deps Mopidy-Iris`.


## Keyboard shortcuts
There are a number of shortcuts available for common actions. This list will grow, but at the moment it's very basic.

- `space` = toggle play/pause
- `ctrl + /` = toggle fullscreen mode
- `delete` = delete currently selected tracks
