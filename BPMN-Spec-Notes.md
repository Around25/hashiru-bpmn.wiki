The BPMN specification contains a comprehensive list of all the BPMN elements and how they should be used. For more details download the formal/11_01_03.pdf document from: http://www.omg.org/spec/BPMN/2.0/About-BPMN/#documents

# Helper elements

The following elements are used by one or multiple elements in the BPMN specification:
- RelationshipDirection: "None", "Forward", "Backward", "Both"
- AssociationDirection: "None", "One", "Both"
- GatewayDirection: "Unspecified", "Converging", "Diverging", "Mixed"
- ProcessType: "None", "Public", "Private"
- AdHocOrdering: "Parallel", "Sequential"
- EventBasedGatewayType: "Parallel", "Exclusive"
- ItemDefinition: itemKind: ItemKind, structureRef: Element, isCollection: Boolean
- ItemKind: "Physical", "Information"
- InputOutputSpecification (will be detailed in the Data section of this page)
  - Attributes
    - dataInputs: DataInput
    - dataOutputs: DataOutput
    - inputSets: InputSet
    - outputSets: OutputSet
  - InputSet: name, dataInputRefs
  - DataInput: name, isCollection, inputSetRefs
  - OutputSet: name, dataOutputRefs
  - DataOutput: name, isCollection, outputSetRefs
- InputOutputBinding (will be detailed in the Data section of this page)
  - inputDataRef: InputSet
  - outputDataRef: OutputSet
  - operationRef: Operation
- DataInputAssociation (will be detailed in the Data section of this page)
- MultiInstanceBehaviour: "None", "One", "All", "Complex"

# BPMN elements

BPMN elements can be grouped in the following categories:
- Flow Objects: Events, Activities, Gateways
- Data: Data Objects, Data Inputs, Data Outputs, Data Stores
- Connecting Objects: Sequence Flows, Message Flows, Associations, Data Associations

In order to build a complete execution engine for BPMN processes the following elements must be supported:

1. Sequence Flows
2. Activities
3. Gateways
4. Events
5. Data Objects

## 1. Sequence Flows (bpmn)

**Attributes**
- id: String
- name: String (optional)
- sourceRef: String
- targetRef: String
- conditionExpression: Expression (optional)

## 2. Activities

**Attributes**
- id: Integer
- name: String (optional)
- isForCompensation: Boolean
- startQuantity: Integer
- completionQuantity: Integer
- ioSpecification: InputOutputSpecification

An activity is a abstract concept that executes an action based on some input data and generates output data.
An empty task can not be executed by the BPMN engine, so the rest of the tasks provide support for executing tasks.

### User Task (optional)
### Send Task
### Receive Task
### Service Task
### Manual Task (optional)
### Script Task
### BusinessRule Task (optional)
### Sub-Process
### Call Activity
### Global Task

## 3. Gateways
## 4. Events
## 5. Data Objects