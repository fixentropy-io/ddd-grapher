```mermaid
	classDiagram
	namespace io-fixentropy-rules-relation {
		class DrageeOne {
			<<ddd/aggregate>>
		}

		class DrageeTwo {
			<<ddd/entity>>
		}
	}
	DrageeOne --> DrageeTwo : field, constructor, method_param
	DrageeOne --> DrageeThree : constructor, method_param

	namespace io-fixentropy-rules-anotherPackage {
		class DrageeThree {
			<<ddd/value_object>>
		}
	}

```