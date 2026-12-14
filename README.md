# lastfmSocials

*note: This repo archived as of 14 Dec. I have moved on to supporting both listenbrainz and last.fm at: [MusicStatstoSocials](https://code.ericmesa.com/djotaku/MusicStatstoSocials)*

Post your last.fm artists' listened stats to your favorite social media sites.

## Usage

If you're posting to mastodon, the first time you need to run lastfmSocials -r . This will give you your access token. Follow the instructions to add this to the config file as noted below.

```bash
Usage of ./lastfmSocials:
  -d    debug mode
  -p string
        period to grab. Use: weekly, quarterly, or annual (default "weekly")
  -r    register the Mastodon client
  -w string
        where to make the post. Use mastodon or bluesky (default "all")
```

## Config

For last.fm get your key and secret at: https://www.last.fm/api/account/create (more about their API at: https://www.last.fm/api) - *note: as of 1 Dec 2026 you need a pro last.fm account to access the API.*

At $HOME/.config/lastfmSocials you should have a secrets.json file that looks like:

If you're only using one of the microblog services, just have junk data in the fields for the service you don't use.

```json
{
        "lastfm":
                {
                        "key": "last.fm key",
                        "secret": "last.fm secret",
                        "username": "last.fm username"
                },
        "mastodon":
            {
                    "access_token": "Mastodon Access Token",
                    "api_base_url": "URL of your Mastodon instance",
                    "clientID": "a string",
                    "clientsecret": "a string",
            },
            "bsky":
            {
                    "Handle": "username.bsky.social",
                    "Sever": "URL of your bluesky instance - bsky.social",
                    "APIkey": "This is your app password from from the bluesky website"
            }
}
```

## Development

Since the code is spread over a few files, be sure to do 

```bash
go run .

go fix .

go build .

```

To make sure it reads in all the files.
