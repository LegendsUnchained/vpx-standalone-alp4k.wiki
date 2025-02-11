## I'm putting together a table, but it keeps crashing

There a number of reasons a table may crash when putting it together. However, there are some ways to narrow down what may be causing it and get the table working. 

- Try setting the "MaxTexDimension =" in the tablename.ini under the [Player] option. 3072, 2048, 1024 are the available options. This will reduce the amount of textures being used and help the table load using less resources. Keep in mind, this may have an effect on the visual quality of the table and the FPS it is able to achieve so be sure to experiment with the different available options to find the best result.