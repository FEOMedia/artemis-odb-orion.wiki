## Intellij: Editor -> File and Code Templates

Templates for writing new operations.

#### ParentingOperation

```java
package ${PACKAGE_NAME};

import se.feomedia.orion.Executor;
import se.feomedia.orion.Operation;
import se.feomedia.orion.OperationTree;
import se.feomedia.orion.ParentingOperation;

#set( $executor = $NAME.replaceAll("Operation", "Executor"))
public class ${NAME} extends ParentingOperation {
	@Override
	public Class<? extends Executor> executorType() {
		return ${executor}.class;
	}

	public void configure(boolean b, Operation ifTrue, Operation ifFalse) {
	}

	public static class ${executor} extends ParentingExecutor<${NAME}> {
		@Override
		protected float act(float delta, ${NAME} op, OperationTree node) {
		}
	}
}

```

#### SingleUseOperation

```java
package ${PACKAGE_NAME};

import com.artemis.annotations.Wire;
import se.feomedia.orion.Executor;
import se.feomedia.orion.OperationTree;
import se.feomedia.orion.operation.SingleUseOperation;

#set( $executor = $NAME.replaceAll("Operation", "Executor"))
public class ${NAME} extends SingleUseOperation {

    @Override
    public Class<? extends Executor> executorType() {
        return ${executor}.class;
    }

    @Wire
    public static class ${executor} extends SingleUseExecutor<${NAME}> {
        @Override
        protected void act(${NAME} op, OperationTree node) {

        }
    }
}
```

#### TemporalOperation

```java
package ${PACKAGE_NAME};

import com.artemis.annotations.Wire;
import se.feomedia.orion.Executor;
import se.feomedia.orion.OperationTree;
import se.feomedia.orion.operation.TemporalOperation;

#set( $executor = $NAME.replaceAll("Operation", "Executor"))
public class ${NAME} extends TemporalOperation {

	@Override
	public Class<? extends Executor> executorType() {
		return ${executor}.class;
	}

	@Wire
	public static class ${executor} extends TemporalOperation.TemporalExecutor<${NAME}> {
		@Override
		protected float act(float delta, float percent, ${NAME} op, OperationTree node) {
			return op.acc - op.duration;
		}
	}
}

```