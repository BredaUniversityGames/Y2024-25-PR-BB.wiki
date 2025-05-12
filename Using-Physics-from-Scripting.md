## Creating a Rigidbody

```js
var shape = ShapeFactory.MakeCapsuleShape(1.7, 0.5) // Or any other shape
var rb = Rigidbody.new(engine.GetPhysics(), shape, layer, lockRotation)
__playerController.AddRigidbodyComponent(rb)
```

1. Create a shape, check ShapeFactory for possible shapes
2. Create a rigidbody by providing the physics module, a shape, the collision layer and whether to lock rotation
3. Add it in the entity as a component

## Setting a collision callback

```js
// Physics callback with the two wren entities as parameters
var onEnterTest = Fn.new { |self, other|

    if (other.GetRigidbodyComponent().GetLayer() == PhysicsObjectLayer.eENEMY()) {
        engine.GetAudio().PlaySFX("assets/sounds/crows.wav", 1.0)
    }
    return
}

var shape = ShapeFactory.MakeCapsuleShape(1.7, 0.5) // height, circle radius
var rb = Rigidbody.new(engine.GetPhysics(), shape, PhysicsObjectLayer.ePLAYER(), false) // physics module, shape, layer, allowRotation
__playerController.AddRigidbodyComponent(rb).OnCollisionEnter(onEnterTest)
```

You can bind OnCollisionEnter and OnCollisionStay callbacks