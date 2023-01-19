## Summary
* Required (static) libraries:
  * [CryptoPP 8.7](https://www.cryptopp.com/#download)
  * [JsonCpp 1.9.5](https://github.com/open-source-parsers/jsoncpp)
  * [Boost 1.81](https://www.boost.org/users/download/)
  * [MongoCXX 3.7](https://github.com/mongodb/mongo-cxx-driver/) **(*)**

* Project needs to be linked with these libraries to be run static:
  * ws2_32.lib
  * Secur32.lib
  * Crypt32.lib
  * BCrypt.lib
  * Dnsapi.lib

* Other Requirements:
  * [GameServer (3.2) resources](https://mega.nz/file/rZ0AiBoZ#4u30e6utHqvLautvdAaNOuQMZREjmc-KYJASiFzeD0I) or [GameServer (3.3) resources] (https://git.crepe.moe/grasscutters/Grasscutter_Resources) **(\**)**

***

**(*)** *MongoCXX library requires the MongoC library to build. Make sure to build static.*

**(\**)** *3.3 Resources might be incompatible with the current server*
