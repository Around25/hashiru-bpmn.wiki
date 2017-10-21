The BPMN specification contains a comprehensive list of all the BPMN elements and how they should be used. For more details download the formal/11_01_03.pdf document from: http://www.omg.org/spec/BPMN/2.0/About-BPMN/#documents

# Required BPMN Elements

In order to build a complete execution engine for BPMN processes the following elements must be supported:

1. Sequence Flows
2. Activities
3. Gateways
4. Events
5. Data Objects

## Helper classes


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