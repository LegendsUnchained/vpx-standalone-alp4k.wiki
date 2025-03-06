## I'm putting together a table, but it keeps crashing

There a number of reasons a table may crash when putting it together. However, there are some ways to narrow down what may be causing it and get the table working. 

- Try setting the "MaxTexDimension =" in the tablename.ini under the [Player] option. 3072, 2048, 1024 are the available options. This will reduce the amount of textures being used and help the table load using less resources. Keep in mind, this may have an effect on the visual quality of the table and the FPS it is able to achieve so be sure to experiment with the different available options to find the best result.

<br>

## I don't want my 4KP to update 

If your router has a firewall, you can block all the known domains used by AtGames to prevent your 4KP from updating. This list is accurate as of firmware version 6.0.28.

Below is the list of domains:

```
cemagic.atgames.net
cemagic-stage.atgames.net
atgames.net
www.atgames.net
arcadenet-api.atgames.net
arcadenet-api-qa.atgames.net
arcadenet-stage-api.atgames.net
assets.atgames.net
stage-malibu.atgames.net
retro-api.atgames.net
retro-api-qa.atgames.net
retro-api-stage.atgames.net
auth.atgames.net
auth-qa.atgames.net
auth-stage.atgames.net
stage-malibu-ws.atgames.net
anycable.atgames.net
anycable-qa.atgames.net
anycable-stage.atgames.net
stage-malibu.direct2drive.com
live-malibu.direct2drive.com
live-malibu-ws.direct2drive.com
stage-malibu-ws.direct2drive.com
```

We will not be providing support or instructions for doing this. The list is provided for your convenience. DO NOT ask for help blocking firmware updates. There is no guarantee that blocking these domains will prevent all updates.