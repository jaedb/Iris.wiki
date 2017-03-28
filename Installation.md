### Prepare your machine

Iris runs as a plugin to [Mopidy](https://github.com/mopidy/mopidy), so make sure you have that installed. For issues related to the Mopidy server, please see the [Mopidy documentation](https://docs.mopidy.com/en/latest/). For the best experience with your local library, we recommend installing [Mopidy-Local-SQLite](https://github.com/mopidy/mopidy-local-sqlite), however this is not required.

### Installing

1. Run `sudo pip install Mopidy-Iris`
2. Start Mopidy `sudo mopidy`
3. Open your Mopidy URL (eg `http://localhost:6680`) and click _Iris_
4. For the best experience, login to Spotify in the _Settings_ page
5. Welcome to Iris!


### Upgrading

You can upgrade from Iris under _Settings_ > _Upgrade_. This is in beta, and you will need to restart Mopidy for the upgrade to complete. Alternatively run `sudo pip install --upgrade Mopidy-Iris`.

If you're experiencing dependency issues, try installing without dependencies `sudo pip install --upgrade --no-deps Mopidy-Iris`.
