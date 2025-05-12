```js
// Physics callback with the two wren entities as parameters
var onEnterTest = Fn.new { |self, other|

    if (other.GetRigidbodyComponent().GetLayer() == PhysicsObjectLayer.eENEMY()) {
        engine.GetAudio().PlaySFX("assets/sounds/crows.wav", 1.0)
    }
    return
}

var shape = ShapeFactory.MakeCapsuleShape(1.7, 0.5) // height, circle radius
var rb = Rigidbody.new(engine.GetPhysics(), shape, true, false) // physics module, shape, isDynamic, allowRotation
__playerController.AddRigidbodyComponent(rb)
var rb = Rigidbody.new(engine.GetPhysics(), shape, PhysicsObjectLayer.ePLAYER(), false) // physics module, shape, layer, allowRotation
__playerController.AddRigidbodyComponent(rb).OnCollisionEnter(onEnterTest)
```