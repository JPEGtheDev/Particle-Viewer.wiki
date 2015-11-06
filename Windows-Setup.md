This should be a setup guide on how to properly prepare a development environment for the Particle Viewer on Windows.

There are only a couple of dependencies that you need to worry about on this install, and they are as follows:
* GLM
* SDL2

As it currently stands, the cmake file should be able to easily find the directories for SDL2 and GLM as long as the following environment variables are set.

* GLM_ROOT_DIR
* SDL2

I currently have SDL2 set up at C:\SDL2\ with the following directories underneath it
* include
* lib


I also have GLM_ROOT_DIR set up at C:\GLM with just the glm directory underneath it which contains... https://github.com/g-truc/glm/tree/master/glm