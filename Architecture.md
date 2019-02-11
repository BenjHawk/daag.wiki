### General Architecture
Portability should always be an issue. Therefore the code should be divided into seperate logic units and connected by reusable interfaces with most universal contracts.

##### Composer
Responsable for the ambience (emotional direction) of the audio atmosphere.

##### Seed
Holds initial values of all (important) parameters. Defines the way how those parameters change (grow) over time (playback / compositing process).

##### Instrument
Defines a sound.

##### FX
Defines a sound-altering mechanism.

##### Parameter
Represents aspects that define audio atmosphere - sounds, timing, etc...

![daag_cd](https://github.com/BenjHawk/daag/blob/master/uml/daag_cd.png)

### VST Communication
daag communicates via VST protocoll with VST instruments.

![vstcommunication_cd](https://github.com/BenjHawk/daag/blob/master/uml/VSTCommunication_cd.png)

### Members Of Audio Atmosphere
[Definition of music](https://en.wikipedia.org/wiki/Music)

![audioatmosphere_cd](https://github.com/BenjHawk/daag/blob/master/uml/audioatmosphere_cd.png)