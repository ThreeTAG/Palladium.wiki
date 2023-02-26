# Setup
Before you start with this, make sure to have read the page about [render layers](Render-Layers) starting at "Creating a Render Layer"!

With GeckoLib you can use their model format for render layers, and even use their animations for them!

For a basic understanding of how modelling for GeckoLib works, read their [wiki](https://github.com/bernie-g/geckolib/wiki/Getting-Started).

To get started create a render layer like this:
```json
{
  "type": "geckolib3:default",
  "model": "test:geo/gecko_model_test.geo.json",
  "texture": "test:textures/models/gecko_model_test.png"
}
```
`model` needs to have the location of your model file. **IMPORTANT:** Your model needs to have the correct bones/groups in them for them to being applied to the player's body parts. The correct ones are `armorHead`, `armorBody`, `armorRightArm`, `armorLeftArm`, `armorRightLeg`, `armorLeftLeg`. You can define custom names for the bones if required, which is explained at the bottom of this page.

`texture` is the texture location for the model. You can use the extensive system of texture described on the main render layer page here.


# Adding animations
You can add looping animations for render layers. In BlockBench name the animation on the right `animation.render_layer.loop`. After saving the animation file, your render layer file can look like this:
```json
{
  "type": "geckolib3:default",
  "model": "test:geo/gecko_model_test.geo.json",
  "texture": "test:textures/models/gecko_model_test.png",
  "animation": "test:animations/gecko_model_test.animation.json"
}
```
You can also define the animation name if you don't want to use `animation.render_layer.loop`. Simply add `animation_name` into this json and give it the name you want.


# Defining custom bone names
If you don't want to use the pre-defined bone names mentioned in the first step, you can tell the render layer to use custom ones like this:
```json
{
  "type": "geckolib3:default",
  "model": "test:geo/gecko_model_test.geo.json",
  "texture": "test:textures/models/gecko_model_test.png",
  "animation": "test:animations/gecko_model_test.animation.json",
  "animation_name": "animation.model.loop",
  "bones": {
    "head": "armorHead",
    "body": "armorBody",
    "right_arm": "armorRightArm",
    "left_arm": "armorLeftArm",
    "right_leg": "armorRightLeg",
    "left_leg": "armorLeftLeg"
  }
}
```
