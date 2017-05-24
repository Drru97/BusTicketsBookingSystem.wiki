* **Situation**: Application features.  
* **Task**: Not enough time to implement all features.  
* **Action**: Trying to implement base CRUD operations and base user inteface.  
* **Result**: Many features remained unimplemented.  

***

* **Situation**: Application GUI.  
* **Task**: Create simple and user-friendly interface.  
* **Action**: Used standard Presentation Framework controls.  
* **Result**: User interface looks simple, old-school and provides necessary features.  

***

* **Situation**: Date and time picker.  
* **Task**: Add control, where administrator can select date and time for creating schedule.  
* **Action**: Because there is not needed control in WPF base library, it was used DateTimePicker from Extended WPF Toolkit.  
* **Result**: Administrator can select date and time.  

***

* **Situation**: Data consistency.
* **Task**: Provide data consistency. Administrator don't be able to delete journey, if there are tickets on it, or delete bus, which is used for trip.
* **Action**: Created properties 'HasDependencies' in ViewModels, which returns true if there are releted data to model. If an entity has dependencies, you should first delete related data.
* **Result**: Application provides data consistency.

***

* **Situation**: Update DataContext while switching tabs.  
* **Task**: DataContext for Tab is load during the first opening. So, if you remove entity from one tab, it still remains on the another tab.  
* **Action**: Used MouseLeftButtonDown event for Labels in Tab's headers. Handlers for this event provides loading DataContext for specified tab during click on it's header.  
* **Result**: DataContext started correctly updated.  