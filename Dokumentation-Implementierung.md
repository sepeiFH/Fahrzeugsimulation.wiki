# 1.Einleitung  
Im Rahmen des Projektes Verkehrssimulation beschreibt diese Dokumentation diverse Funktionen, Parameter und Schnittstellen der bereits gezeigten Klassen in der Dokumentation Softwaredesign. An dieser Stelle sei erwähnt, dass die folgenden Beschreibungen auf Englisch sind, da für die Source-Code Kommentare ebenfalls diese Sprache bevorzugt wurde.


# 2. Komponente Ampelsteuerung  
## 2.1 Klasse TrafficAgent 

### 2.1.1 public Task GetTrafficAgentTask()  
   **Description:**  
   * Creates the traffic agent task from Task Factory   
  
   **Parameters:**
   * none
  
   **Return value:** 
   * Standard-System.Threading.Tasks.TaskFactory for the current task  
  
### 2.1.2 public void StartTrafficAgent()  
   **Description:**  
   * Starts the traffic agent task   
  
   **Parameters:**
   * none
  
   **Return value:** 
   * void  
  
### 2.1.3 public void StopTrafficAgent()  
   **Description:**  
   * Stops the traffic agent task
  
   **Parameters:**
   * none
  
   **Return value:** 
   * void  
  
### 2.1.4 private void TickLogic(CancellationToken cancelToken)  
   **Description:**  
     Query the initial data of the simulation interface (map, config(TODO).Starts a Stopwatch for the clock, so that there 
     is the given amount of ticks within a second.Also calls the update method of all traffic light objects and send the 
     updated objects to the simulation.
  
   **Parameters:**
   * **cancelToken:** Token which tells the working loop that the program should stop
  
   **Return value:** 
   * void  
  
### 2.1.5 private TrafficLight.LightStatus convertLightStatus(ServiceReference1.TrafficLightStatus status)  
   **Description:**  
     Converts the status of the traffic lights from the interface type into the internal type
  
   **Parameters:**
   * **status:** light status to be converted (from interface type to internal type)
  
   **Return value:** 
   * TrafficLight.LightStatus  
  
### 2.1.6 private ServiceReference1.TrafficLightStatus convertLightStatus(TrafficLight.LightStatus status)  
   **Description:**  
     Convert the status of the traffic lights from the internal type into the interface type
  
   **Parameters:**
   * **status:** light status to be converted (from internal type to interface type)
  
   **Return value:** 
   * TrafficLight.LightStatus  
  
### 2.1.7  private TrafficLightGroup.Position convertLightPosition(ServiceReference1.TrafficLightPosition oldPosition)  
   **Description:**  
     Convert the position of the traffic lights from the interface type into the internal type
  
   **Parameters:**
   * **oldPosition:** light position to be converted (from interface type to internal type)
  
   **Return value:** 
   * TrafficLightGroup.Position  
  
### 2.1.8  public void SetUpdatedTrafficLightData()  
   **Description:**  
     Convert the internal traffic lights into traffic lights of the interface type and PUSH the traffic lights via the 
     interface to the simulation.
  
   **Parameters:**
   * none
  
   **Return value:** 
   * void  
  
### 2.1.9  public void GetTrafficLightData()  
   **Description:**  
     Pulls the traffic lights from the simulation interface and convert them into internal traffic lights
  
   **Parameters:**
   * none
  
   **Return value:** 
   * void  

## 2.2 TrafficLight  
  
 ### 2.2.1  private void changeState()  
   **Description:**  
     Changes the state from the actual state to the next state
  
   **Parameters:**
   * none
  
   **Return value:** 
   * void  

### 2.2.2  public void update(ref bool stateChanged)  
   **Description:**  
     Check if current tick count is big enough to change the state and change the state if necessary. Also updates the 
     stateChanged reference
  
   **Parameters:**
   * **stateChanged:** Reference to the value which tells if a traffic light has changed his state 
  
   **Return value:** 
   * void   
 
## 2.3 TrafficLightGroup  
  
### 2.3.1 public void setOffset()  
   **Description:**  
     Sets the Offset of a traffic light group, depending on the amount of traffic lights in the group
  
   **Parameters:**
   * none
  
   **Return value:** 
   * void   
  
### 2.3.2 public void SetDuration()  
   **Description:**  
     Sets the Duration of all traffic lights in the group
  
   **Parameters:**
   * none
  
   **Return value:** 
   * void 

### 2.3.3  public void UpdateTrafficLights(ref bool stateChanged)  
   **Description:**  
     Calls the update method of all traffic lights in the group
  
   **Parameters:**
   * **stateChanged:** Reference to the value which tells if at least one traffic light has changed his state
  
   **Return value:** 
   * void  

 


 