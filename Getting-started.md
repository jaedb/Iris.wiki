Iris is a frontend for the Mopidy music server. The purpose of Iris is to pull together a variety of music sources and present them in an extremely functional and user-friendly experience. All of your Mopidy extensions are accessible with Iris.

## Installing
### Requirements
- [Mopidy](https://docs.mopidy.com/en/latest/installation/)
- [Mopidy-Spotify](https://github.com/mopidy/mopidy-spotify) (recommended, not required)
- [Mopidy-Local](https://github.com/mopidy/mopidy-local) (recommended, not required)

### Installation
#### To install using PIP
1. Run `sudo python3 -m pip install Mopidy-Iris`.
2. Run `sudo sh -c 'echo "mopidy  ALL=NOPASSWD:   /usr/local/lib/python3.7/dist-packages/mopidy_iris/system.sh" >> /etc/sudoers'` to allow mopidy user sudo permission to run the Iris installer. If you've customised your install location, make sure you change the path to Iris' `system.sh` file.

#### To install manually
1. Pull code base `git clone git@github.com:jaedb/Iris.git`
2. Install package `sudo python3 setup.py install`
3. Run `sudo sh -c 'echo "mopidy  ALL=NOPASSWD:   XXX/mopidy_iris/system.sh" >> /etc/sudoers'` to allow mopidy user sudo permission to run the Iris installer, where XXX is your path to Iris (eg `/var/www/iris/`).

#### To install using Docker
1. Clone this repository or create an empty directory `iris` and refer to this repository for sample files.
2. Create `./docker-compose.yml` ([sample](https://github.com/jaedb/Iris/blob/master/docker-compose.example.yml)) and update as required.
3. Create file `./docker/mopidy.conf` ([sample](https://github.com/jaedb/Iris/blob/master/docker/mopidy.example.conf)) and update as required
4. Run `docker-compose up`
5. If you're running Docker on a Mac using pulseaudio
   - Follow [these instructions](https://stackoverflow.com/questions/40136606/how-to-expose-audio-from-docker-container-to-a-mac) to install Pulseaudio
   - Edit `docker-composer.yaml` to include:
```
mopidy:
  environment:
    - PULSE_SERVER=docker.for.mac.localhost
  volumes:
    - ~/.config/pulse:/home/pulseaudio/.config/pulse
```
   - Edit `mopidy.conf` to include:
```
[audio]
output = pulsesink server=docker.for.mac.localhost
# Or use the following for both pulseaudio AND snapcast
#output = tee name=t t. ! queue ! pulsesink server=docker.for.mac.localhost t. ! audioresample ! audioconvert ! audio/x-raw,rate=48000,channels=2,format=S16LE ! wavenc ! filesink location=/tmp/snapfifo
```

### Configuration
Iris will work for most users out-of-the-box. You can customise some of the configuration settings if you wish.

These **optional** values are defined in your `mopidy.conf` file. They can be set in the `[iris]` section. 
- `country`
  - Spotify-based country code
  - Defaults to `nz`
- `locale`
  - Spotify-based locale code
  - Defaults to `en_NZ`
- `spotify_authorization_url` 
  - The URL to use as Spotify OAuth gateway. This is only used when you authenticate Iris with Spotify.
  - If you wish to configure and host your own gateway script see the example [`auth_spotify.php`](https://github.com/jaedb/Iris/blob/master/build_tools/auth_spotify.php) script.
  - Defaults to `https://jamesbarnsley.co.nz/auth_spotify.php`
- `lastfm_authorization_url`
  - The URL to use as LastFM OAuth gateway. This is only used when you authenticate Iris with LastFM.
  - If you wish to configure and host your own gateway script see the example [`auth_lastfm.php`](https://github.com/jaedb/Iris/blob/master/build_tools/auth_lastfm.php) script.
  - Defaults to `https://jamesbarnsley.co.nz/auth_lastfm.php`
- `data_dir`
  - Path to Iris-specific data. Useful for Docker containers and exporting your commands.
  - Defaults to `$XDG_DATA_DIR/iris`
- `snapcast_enabled`
  - Enable Snapcast configuration section
  - Defaults to `true`
- `snapcast_host`
  - Hostname/IP of the Snapcast server
  - Defaults to `localhost`
- `snapcast_port`
  - Port of the Snapcast control interface
  - Defaults to `1780`
- `snapcast_stream`
  - Name of this Mopidy instance Snapcast stream for Iris to send track metadata to. This should match your stream definition in `snapserver.conf` (eg where `Default` in `pipe:///tmp/snapfifo?name=Default&sampleformat=48000:16:2&control_url=https://iris.local:443`)
  - Defaults to `Default`

Read the [Mopidy documentation](https://docs.mopidy.com/en/latest/config/) for more information about configuring your Mopidy setup.

## Running

1. Start the Mopidy server: `service mopidy start` (or `mopidy` if you are *not* [running Mopidy as a service](https://docs.mopidy.com/en/latest/running/service/)).
2. Open your browser at `http://localhost:6680/iris/` (or `http://hostname:6680/iris/`, where `hostname` is your server's hostname or IP address).

_Tip: you can build a shareable link to pre-populate the Initial Setup step by appending your host and port values to the url. For example: https://my-iris-proxy/iris/initial-setup?host=my-other-iris-proxy&port=1234_

## Upgrading

#### To upgrade within Iris (Beta)
1. Ensure you're [running Mopidy as a service](https://docs.mopidy.com/en/latest/running/service/)
2. If you haven't already, run `sudo echo "mopidy  ALL=NOPASSWD:   /usr/local/lib/python3.7/dist-packages/mopidy_iris/system.sh" >> /etc/sudoers` to allow mopidy user sudo permission to run the Iris installer. If you've customised your install location, make sure you change the path to Iris' `system.sh` file.
3. You can now upgrade using the *Upgrade* button under *Settings*. Mopidy will restart after upgrade is complete.

### Upgrade using PIP
1. Run `sudo python3 -m pip install --upgrade Mopidy-Iris`.
2. Restart Mopidy

If you're experiencing dependency issues, try installing without dependencies `sudo python3 -m pip install --upgrade --no-deps Mopidy-Iris`.

Note: if you are *not* [running Mopidy as a service](https://docs.mopidy.com/en/latest/running/service/) then you can omit `sudo` from `python -m pip...` commands.
