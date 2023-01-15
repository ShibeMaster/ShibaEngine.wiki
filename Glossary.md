I'm going to go through definitions of most of the terminology that I'll be using during the rest of this documentation, this probably won't be all to use for many of you but I'm going to do it anyway.

**Component** - A component is an attachment to an entity that is either managed by the engine or created by the user.

**Core Component** - A core component refers to components that are handled by the engine itself, not components created by the user.

**Entity** - An entity is a holder of components, all entities are required to have a transform component.

**Project** - A project includes pretty much everything that the user has created, I honestly can't really think of a definition for this one.

**Scene** - A scene is a hierarchy of entities that are stored in ".ShbaScene" files.

**Scene View** - The scene view is the window that shows the frame buffer used for rendering everything from the scene camera.

**Game View** - The game view is what is actually happening in the game, the window that shows everything rendered from the perspective of the camera component.

**AABB** - Stands for "Axis Aligned Bounding Box"

**Runtime** - When runtime gets referred to runtime I'm either talking about when a game is being tested in the editor, or when a game is being run after compilation.

**Script** - A script is pretty much referring to a user-created component.

**Sprite** - A 2D image.

**Model** - A 3D model.

**Instance** - A scripting reference to an entity in a scene.

**Primitive** - A basic 3d shape. (e.g. cube, cylinder, sphere, etc.)

**Console** - The text that is displayed in the console window of the engine.

**Shader** - A GLSL shader that is responsible for how each vertex gets rendered.
