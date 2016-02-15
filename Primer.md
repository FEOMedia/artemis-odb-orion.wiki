## Anatomy of an Operation

Each operation type is bundled together with an Executor. Operations are the _pure data_ part, while Executors perform the logic, similar to how components and entity systems work. 

Executors must be annotated with `@Wire`, even if they don't inject any fields. Instantiation and injection happen only once per type and world - each Executor is exclusively tied to a single Operation class, so refrain from storing per-Operation state in Executors. Failing to do so breaks serialization.

`OperationSystem` must be added to the world for operations to come into effect.

## Initial code boilerplate
```java
World world = new World(new WorldConfiguration()
    .setSystem(OperationSystem.class)
// ... and so on
```

#### boilerplate with serialization configured
```java
World world = new World(new WorldConfiguration()
    .setSystem(OperationSystem.class)
    .setSystem(WorldSerializationManager.class)
// ... and so on

WorldSerializationManager worldSerializer =
    world.getSystem(WorldSerializationManager.class);

JsonArtemisSerializer backend =
    new JsonArtemisSerializer(world);
backend.prettyPrint(true);
InterpolationSerializer.registerAll(backend);
backend.register(OperationTree.class,
    new OperationTreeSerializer(world));
worldSerializer.setSerializer(backend);
```

## Style

```java
import static se.feomedia.orion.OperationFactory.*;

Entity e = ...
sequence(
    parallel(
        sequence(
            moveTo(xy(x, y)), // project-specific
            moveBy(xy(0, type.size)), // project-specific
            moveBy(xy(0, -type.size), seconds(.6f), bounceOut)
        ),
        sequence(
            sizeTo(xy(-1, 0)), // project-specific
            delay(seconds(.2f)),
            sizeTo(xy(-1, type.size), seconds(.4f), swing)
        )
    ),
    sendEvent(POPUP_ANIMATION_DONE) // project-specific
).register(e);
```

To keep the syntax lean, statically import all operation methods. `se.feomedia.orion.OperationFactory` contains static methods for core operations. Projects are expected to provide their own factories, with operations acting on component types local to the project.

## Core Abstract Operation Types
- __`ParentingOperation:`__ host child operations.
  - __Core operations:__ `SequenceOperation`, `ParallelOperation`, `IfElseOperation`, `RepeatOperation`, `UniqueOperation`
- __`SingleUseOperation:`__ run only once.
  - __Core operations:__ `KillOperation`
- __`TemporalOperation`:__ have duration.
  - __Core operations:__ `DelayOperation`
- __`Operation`:__ is the most raw form and basis for all other operation types.
  - __Core operations:__ `DelayTickOperation`, `ZeroOperation`

## A Minimal Operations Factory

As artemis-odb doesn't ship with any pre-defined components, project-specific operations tend to outnumber core operations. It is recommended to put all custom operations into a factory class:

```java
import static se.feomedia.orion.OperationFactory.*;

public final class MyOperations {
    private MyOperations() {}

    public static MoveByOperation moveBy(Vector2 destination,
                                         float duration,
                                         Interpolation interpolation) {

        // allocate operation from OperationFactory#operation
        MoveByOperation op = operation(MoveByOperation.class);
        // OperationFactory#configure temporal operation
        configure(op, duration, interpolation);
        op.dest.set(destination);

        return op;
    }

    public static MoveByOperation moveBy(Vector2 destination) {
        return moveBy(destination, 0, Interpolation.linear);
    }

    // more operations
}
```

Operations come in a few different forms. The above `MoveBy` operation could look something like:

```java
public class MoveByOperation extends TemporalOperation {

    final Vector2 src = new Vector2();
    final Vector2 dest = new Vector2();

    @Override
    public Class<? extends Executor> executorType() {
        return MoveByExecutor.class;
    }

    @Override
    public void reset() {
        super.reset();
        src.setZero();
        dest.setZero();
    }

    @Wire
    public static class MoveByExecutor
            extends TemporalOperation.TemporalExecutor<MoveByOperation> {

        private ComponentMapper<Position> positionMapper;

        @Override
        protected void begin(MoveByOperation op, OperationTree node) {
            super.begin(op, node);
            op.src.set(positionMapper.get(op.entityId).xy);
            op.dest.add(op.src);
        }

        @Override
        protected void act(float delta,
                           float percent,
                           MoveByOperation op,
                           OperationTree node) {

            Vector2 pos = positionMapper.get(op.entityId).xy;
            pos.set(op.src).interpolate(op.dest, percent, op.interpolation);
        }
    }
}
```