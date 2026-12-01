![Brainwave Orb](banner.svg)

# Brainwave Orb

Mix delta, theta, alpha, beta and gamma rhythms into one chrome orb and a simulated EEG trace. This is a simulation of brainwave bands, not a recording of anyone's brain.

[Try it live](https://koushiki1122.github.io/brainwave-orb/)

## How to use

- Pick a state (Deep sleep, Calm, Focus, Flow, Alert) or move the five band sliders yourself.
- The orb's surface ripples with the mix, and the strongest band is named in the corner.
- **Sound** plays a soft tone whose tremolo follows the strongest band. It is a stylised effect, not a brain stimulation tool.
- Rate how beautiful each state looks from 1 to 5 (or press **1** to **5**).

## Data you can download

Every rating can be saved to a CSV on your own device with these columns:

```
time,state,delta,theta,alpha,beta,gamma,dominant,rating
```

`state` is `custom` once you move a slider.

## Privacy

Everything runs in your browser. Nothing is uploaded to a server of mine.

## Built with

Canvas 2D, Web Audio. A single `index.html`, no build step. To run it locally, open the file in a browser.

## Note

This is a learning tool and a demonstration, not a validated research instrument.

By [Koushiki Roy](https://github.com/KOUSHIKI1122)
