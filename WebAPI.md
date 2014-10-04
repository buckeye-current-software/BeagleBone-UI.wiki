# API reference

## Single variable

### URI
`/api/message/<messageName>`

### Parameters
`<messageName>`
* how are we going to refer to CAN messages?

### Response
JSON:
`{ <messageName>: <messageValue>,
   status: <messageStatus>,
   unit: <messageUnit> }`

Variable       |  Meaning 
---------------|------------
messageName    | The message name passed in the request
messageValue   | The numeric value of the message
messageStatus  | The status of the message, one of: "OK", "Warn", "Fail", "NoData"
messageUnit    | The unit of the message (SI abbreviation), e.g., "kW" or "mV"

## Bike status

### URI
`/api/vehicleStatus`

### Response
JSON:
`{ highVoltage: <HVStatus>,
   EStop: <EStopStatus>,
   FrameFault: <FrameFaultStatus> }`

Variable       |  Meaning 
---------------|------------
highVoltage    | The vehicle HV status (main_cont || precharge_cont), "True" or "False"
EStop          | The state of the emergency stop button, "True" or "False" ("True" means the emergency stop is activated / open)
FrameFault     | The vehicle frame fault status, "True" or "False"