[[Home]] > Disclaimer

What you should know before using this library:

## ArtClientLib is an _unofficial_ library. ##
Thom Robertson and Incandescent Workshop are not involved with its development and do not provide support for it. Please don't bother them with questions about it.

## Stuff might not work. ##
There is no official public documentation of the Artemis protocol. A library such as ArtClientLib is made possible through reverse engineering, requiring careful observation of Artemis network traffic and experimentation to learn how game data is formatted. ArtClientLib is a very good implementation of the Artemis protocol, but under these circumstances it is next to impossible to guarantee that it is 100% accurate. Also, new Artemis releases are likely to break this library until a contributor can figure out what changes were made and update things accordingly.

## There is no official support. ##
[Bug reports and feature requests](https://github.com/rjwut/ArtClientLib/issues) are welcome, and I'm happy to try to answer questions. However, ArtClientLib is developed in my spare time, and as such, I can't guarantee support for it. I can't make any promises to address your requests, bug reports or questions in a timely fashion.

## Use at your own risk. ##
This software is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; not even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

## Don't pirate Artemis. ##
ArtClientLib is intended to allow you to enhance your Artemis experience with custom behavior. However, using a custom Artemis client or server proxy does not release you from the obligation to license the Artemis software. If you are playing Artemis without a license, either with stock or custom software, you are engaging in software piracy and inhibiting the future development of Artemis. If you don't have a license, please support Thom by purchasing one now. As of this writing, you can get six licenses (a server and five clients, enough for a full bridge) for $40 from the [Artemis home page](http://sites.fastspring.com/artemis/product/artemis2spaceshipbridgesimulator). Artemis is also available on [Steam](http://store.steampowered.com/app/247350/) for $6.99 for a single license or $34.99 for six. Mobile versions of Artemis are available for [Android](https://play.google.com/store/apps/details?id=incandescent.game.artemis&hl=en%22) and [iOS](https://itunes.apple.com/us/app/artemis-spaceship-bridge-simulator/id578372500?mt=8) for $2.99.

## We'd love to see what you do with it! ##
If you make something cool from this, we'd love to know. Crediting this library would be appreciated, as would sharing any improvements you make, to potentially include upstream contributions in the form of pull requests.

## You can help make ArtClientLib better. ##
There are several ways that you can assist in ArtClientLib's development:
* Found a bug or missing feature? [Check to see if we already know about it.](https://github.com/rjwut/ArtClientLib/issues) If not, you can [submit a new issue](https://github.com/rjwut/ArtClientLib/issues/new).
* Handy with a packet sniffer? Join in the effort to document the Artemis protocol. [This page](https://github.com/rjwut/ArtClientLib/wiki/Contributing-to-ArtClientLib) has details. If you discover something new in the protocol, you are encouraged to update the [wiki](https://github.com/rjwut/ArtClientLib/wiki/Artemis-Packet-Protocol).
* Are you a Java developer? Feel free to implement a feature or bug fix yourself! Fork the repository, apply the changes to your copy, then submit a pull request. Note that it is preferred that changes be applied to the next release branch, not master.