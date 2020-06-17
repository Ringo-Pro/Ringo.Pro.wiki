# Introduction

The goal of the music player is that users can click on a track and the music player starts playing the chosen track:
![8e20e15222af9b19152a00395b98abb1](https://user-images.githubusercontent.com/47485018/84899836-837a1880-b0a9-11ea-8a41-dfd2375e1bfe.gif)

It's also possible for users to scrub through the track, and adjust the volume. The challenge With the music players is that is had to be accessible form every page on the app, and it should keep the current state.
![258f06fc8e9a668601bc2aad94332e04](https://user-images.githubusercontent.com/47485018/84899988-b9b79800-b0a9-11ea-9d93-0320f86a5401.gif)

# How it works

The music player is powered by the [Spotify Web Playback SDK](https://developer.spotify.com/documentation/web-playback-sdk/quick-start/#introduction) this is as stated by Spotify:

>The Web Playback SDK is client-side JavaScript library which allows you to create a new player in Spotify Connect and play any audio track from Spotify in the browser via Encrypted Media Extensions.

The SDK is initialized under the link to the library, this is done by setting the onSpotifyWebPlaybackSDKReady event which is triggered in the following manner:

```js
window.onSpotifyWebPlaybackSDKReady = () => {
  const token = '[My Spotify Web API access token]';
  const player = new Spotify.Player({
    name: 'Ringo Pro Player',
    getOAuthToken: cb => { cb(token); }
  });


  // Connect to the player!
  player.connect();
};
```

Within this event you can trigger other events, the ones we used are:

* getCurrentState
```js
    player.getCurrentState().then(state => {
        if(!state){
            // nowPlaying.children[0].textContent = 'Click on a song!'
            // console.error('User is not playing music through the Web Playback SDK')
            console.log('User is not playing music through the Web Playback SDK')
            fetch('https://api.spotify.com/v1/me/player', {
                method: 'GET',
                headers: {
                'Content-Type': 'application/json',
                'Authorization': `Bearer ${token}`
            }})
                .then(res => res.json())
                .then(body => {
                    console.log(body)
                    nowPlaying.children[0].textContent = body.item.name
                    nowPlaying.children[1].textContent = body.item.artists[0].name
                
                    albumArt.src = body.item.album.images[2].url
                })

            return
        }

        let {
            current_track,
            next_tracks: [next_track]
        } = state.track_window

        console.log('Currently Playing', current_track);
        console.log('Playing Next', next_track);


    })
```

* player-state-changed:
```js
let currState = {}
player.addListener('player_state_changed', state => {
  currState.paused = state.paused;
  currState.position = state.position;
  currState.duration = state.duration;
  currState.updateTime = performance.now()
  currState.current_track = state.track_window.current_track
});
```

* setVolume:
```js
    volume.addEventListener('mouseup', function(){

        player.setVolume(this.value).then(() => {
            console.log('volume updated to: ', this.value)
        })
    })
```
* togglePlay:
```js
    pauseButton.addEventListener('click', (event) => {
        player.togglePlay().then(() => {
            
        })
    })
```
* seek:
```js
    trackProgression.addEventListener('mouseup', function(){
        // console.log('yeet: ', this.value)
        player.seek(this.value).then(() => {
            console.log('Changed position!');
        })
    })
```

In order to play the track an eventListener is added to the each track's album image:
```js
            mutations.forEach(function(mutation) {
              if(mutation){
 
                  const playButtonList = document.querySelectorAll('.playButton')
 

                  playButtonList.forEach((playButton) => {

                    playButton.addEventListener('click', start)

                })
              }
            })
```

which fires the start function:
```js
        function start(){
            // console.log(this.id)
            trackProgression.stepDown(trackProgression.value)
            return play({
                playerInstance: player,
                spotify_uri: this.id,
            })
        }
```