A game object is basically everything used in the game within a [Scene](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/Core). Game objects can be rendered, can be controllers for player life, player status ... just about anything. Every game object inherits from the base class GameObject and every game object should implement the following methods.

* _start_() - called once, when the game object is added in the scene

* _update_() - called every frame 

* _draw_() - called every time it is necessary to draw the object and defines how the object is rendered

Every game object has only one attribute a [Transform](https://github.com/aloysiogl/PygameAloysioAndreSebastiao/wiki/Transform). Below it is possible to see the GameObject implementation.

`class GameObject:

    def __init__(self, transform):
        """
        Every game object must be associated with a position rotation and scale
        :param transform: the transform quantities for the object
        """
        self.transform = transform

    @abc.abstractmethod
    def start(self):
        """
        This method runs once the object is instantiated
        """
        pass

    @abc.abstractmethod
    def update(self):
        """
        This method runs each frame
        """
        pass

    @abc.abstractmethod
    def draw(self):
        """
        This codes draws the game object in the screen
        """
        pass

    def add_collider(self, collider):
        """
        This code places the collider in the scene
        :param collider: the collider to be added in the scene
        """

        SceneManager.get_current_scene().colliders_map[self] = collider

    def destroy(self):
        """
        This code destroys the game object
        """

        SceneManager.get_current_scene().game_objects_list.remove(self)
        if hasattr(self, 'collider'):
            del SceneManager.get_current_scene().colliders_map[self]`