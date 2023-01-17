Using KubeJS you can also animate the player model itself.

# Animating the player model parts
```js
// Register custom animations
PalladiumEvents.registerAnimations((event) => {
    event.register('test/ability_test', 10, (entity) => {
        // Handling for defining when the ability is active
        return entity.isCrouching();
    }).animate(
        (model, entity, limbSwing, limbSwingAmount, ageInTicks, netHeadYaw, headPitch, partialTicks) => {
            model.rightArm.xRot = 1.57;
        }
    );
});
```
This will set the right arm's x-rotation to 90°. Setting rotation of model parts directly takes in [radian instead of degrees](https://www.rapidtables.com/convert/number/degrees-to-radians.html).


If you use an interpolated integer ability, you can even make a smooth transition to rotation:
```js
// Register custom animations
PalladiumEvents.registerAnimations((event) => {
    event.register('test/ability_test', 10, (entity) => {
        // Handling for defining when the ability is active
        return animationUtil.smooth(getAbility(entity, partialTicks)) > 0.0;
    }).animate(
        (model, entity, limbSwing, limbSwingAmount, ageInTicks, netHeadYaw, headPitch, partialTicks) => {
            const progress = animationUtil.smooth(getAbility(entity, partialTicks));
            model.rightArm.xRot = 1.57 * progress;
        }
    );
});

// Helper function to easily get the animation progress of the player (if the ability is existent)
function getAbility(entity, partialTicks) {
    // gets the ability, arguments: <entity>, <power ID>, <ability key used in the json>
    // see: data/test/powers/kubejs_animation_test.json
    const ability = abilityUtil.getEntry(entity, 'test:kubejs_animation_test', 'toggle_animation');

    // if it exists
    if (ability) {
        // get the 'value' property of the ability which stores the timer, and divide it by our max value. This will return a float value from 0.0 to 1.0 representing the state of the animation
        // lerp function here is used to create a perfect smooth animation for the inbetween tick frames
        return lerp(ability.getPropertyByName('prev_value'), ability.getPropertyByName('value'), partialTicks) / ability.getPropertyByName('max_value');
    } else {
        // just return 0
        return 0.0;
    }
}

function lerp(value1, value2, amount) {
    amount = amount < 0 ? 0 : amount;
    amount = amount > 1 ? 1 : amount;
    return value1 + (value2 - value1) * amount;
}
```


# First Person Animations
Rotating your arm in first person works quite differently:
```js
// Register custom animations
PalladiumEvents.registerAnimations((event) => {
    event.register('test/ability_test', 10, (entity) => {
        // Handling for defining when the ability is active
        return entity.isCrouching();
    }).animate(
        (model, entity, limbSwing, limbSwingAmount, ageInTicks, netHeadYaw, headPitch, partialTicks) => {
            // your animation stuff
        }
    ).animateFirstPerson((poseStack, player, isRightArm, partialTicks) => {
        poseStack.rotateX(10.0);
    });
});
```
You can use `rotateX`/`rotateY`/`rotateZ` on the `poseStack` to rotate the arm, or even use `.translate(x, y, z)` to move the arm around. The rotate functions use degrees here however.


# Rotating/moving/scaling the player model
You can also tweak the entire player rendering:
```js
// Register custom animations
PalladiumEvents.registerAnimations((event) => {
    event.register('test/ability_test', 10, (entity) => {
        // Handling for defining when the ability is active
        return entity.isCrouching();
    }).animate(
        (model, entity, limbSwing, limbSwingAmount, ageInTicks, netHeadYaw, headPitch, partialTicks) => {
            // your animation stuff
        }
    ).rotations((playerRenderer, player, oseStack, geInTicks, rotationYaw, partialTicks) => {
        poseStack.rotateX(10.0);
    });
});
```
You can use `rotateX`/`rotateY`/`rotateZ` on the `poseStack` to rotate the player, or even use `.translate(x, y, z)` to move the player around. The rotate functions use degrees here however.