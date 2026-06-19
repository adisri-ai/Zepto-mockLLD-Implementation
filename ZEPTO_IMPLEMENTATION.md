# Functional Requirements  
1. We should be able to manage inventory  
2. We should have replenish strategies (monthly/weekly) and should be scalable  
3. We can have multiple inventory store and can be extended.  
4. User should be able to see all items in dark store near to him/her(5km)  
5. If one Darkstore cannot fulfill order, we split the order to be fulfilled by multiple darkstores by multiple delivery agents.   
# UML Diagram  
```text
+----------------------+
|        Item          |
+----------------------+
| itemNo               |
| itemName             |
+----------------------+

+----------------------+
|     ItemFactory      |
+----------------------+
| + createItem()       |
+----------------------+

+---------------------------+
|    ReplenishStrategy      |
+---------------------------+
| + isReplenishNeeded()     |
| + performReplenish()      |
+---------------------------+
          ^                           ^
          |                           |
+----------------------+   +----------------------+
| WeeklyReplenish      |   | ThresholdReplenish  |
+----------------------+   +----------------------+

+----------------------+
|    InventoryStore    |
+----------------------+
| storeItems           |
| replenishStrategy    |
+----------------------+
| + addItem()          |
| + removeItem()       |
+----------------------+

+----------------------+
|   InventoryManager   |
+----------------------+
| inventoryStore       |
+----------------------+
| + addStock()         |
| + removeStock()      |
+----------------------+

+----------------------+
|      Location        |
+----------------------+
| x                    |
| y                    |
+----------------------+

+----------------------+
|      DarkStore       |
+----------------------+
| location             |
| inventoryStore       |
| inventoryManager     |
+----------------------+

+----------------------+
|   DarkStoreFactory   |
+----------------------+
| + createDarkStore()  |
+----------------------+

+----------------------+
|   LocationService    |
+----------------------+
| instance             |
+----------------------+
| + getInstance()      |
| + findNearest()      |
+----------------------+

+----------------------+
|   DarkStoreManager   |
+----------------------+
| darkStores           |
| locationService      |
+----------------------+
| + addDarkStore()     |
| + removeDarkStore()  |
| + allocateDarkStore()|
+----------------------+

+----------------------+
|        Cart          |
+----------------------+
| selectedItems        |
+----------------------+
| + addItem()          |
| + removeItem()       |
+----------------------+

+----------------------+
|     CartFactory      |
+----------------------+
| + createCart()       |
+----------------------+

+----------------------+
|   DeliveryPartner    |
+----------------------+
| empId                |
| name                 |
+----------------------+

+----------------------+
|   DeliveryManager    |
+----------------------+
| deliveryPartners     |
| locationService      |
+----------------------+
| + allocatePartner()  |
+----------------------+

+----------------------+
|   PaymentManager     |
+----------------------+
| paymentService       |
| paymentController    |
+----------------------+
| + performPayment()   |
+----------------------+

+----------------------+
|        Order         |
+----------------------+
| orderId              |
| cart                 |
| destinationLocation  |
| deliveryPartner      |
| paymentService       |
| request              |
+----------------------+

+----------------------+
|    OrderManager      |
+----------------------+
| orderStatus          |
| darkStoreManager     |
| deliveryManager      |
| paymentManager       |
+----------------------+
| + placeOrder()       |
+----------------------+

+----------------------+
|      ZeptoApp        |
+----------------------+
| orderManager         |
| itemFactory          |
+----------------------+
| + openApp()          |
| + closeApp()         |
| + createCart()       |
| + placeOrder()       |
+----------------------+
```
# Design Patterns used  
1. **Facade Design Pattern** : To encapsulate the complete application into to one single point of communication.
   ```
          // Facade - design pattern - the encapsulationm of all functionalities 
          public class ZeptoApp{
              private static ZeptoApp instance = null;
              OrderManager orderManager;
              ItemFactory ItemFactory;
              private static ZeptoApp(){
                  orderManager = OrderManager.getInstance();
                  return;
              }
              public static ZeptoApp getInstance(){
                  if(instance==null){
                      instance = new ZeptoApp();
                  }
                  return instance;
              }
              public void openApp(){
                  return;
              }
              public void closeApp(){
                  return;
              }
              public void createCart(){
                  return;
              }
              public void placeOrder(Order order){
                  orderManager.placeOrder(order)
              }
              public void addItem(){
                  return;
              };
              public void removeItem(){
                  return;
              };
          }
2. **Singleton Design Pattern** : To avoid duplication of the order manager which is more reliable as a single enity.
   ```
             // Singleton - class: Only on Delivery Manager is needed to allot delivery partner
          public class DeliveryManager{
              private static DeliveryManager dev = null;
              HashMap<DeliveryPartner , String> deliveryPartners;
              LocationService locationService;
              private static DeliveryManager(){
                  deliveryPartners = new HashMap<>();
                  locationService  = LocationService.getInstance();
              }
              public static getInstance(){
                  if(dev == null) dev = new DeliveryManager();
                  return dev;
              }
              public void allocateDeliveryPartners(Location loc){
                  return;
              }
          }
3. **Factory Design Pattern**  : To encapsulate the creation of a new item for the end user.
   ```
          // Factory-design pattern for defining new items
          public class ItemFactory{
              public Item createItem(String itemNo , String itemName){
                  return new Item(itemNo , itemName);
              }
          }
4. **Strategy Design Pattern** : To define a blueprint for every strategy to be implemented for restoring of inventory.
   ```
          // Strategy-design pattern : Definining different strategies for replenishment of darkstores.
          public interface ReplenishStrategy{
              public boolean isReplenishNeeded(DarkStore ds);
              public void perfromReplenish(DarkStore ds);
          }
          public class WeeklyReplenish implements ReplenishStrategy{
              public boolean isReplenishNeeded(DarkStore ds){
                  //logic code 
                  return true;
              }
              public boolean perfromReplenish(DarkStore ds){
                  //logic code 
                  return;
              }
          }
          public class ThresholdReplenish implements ReplenishStrategy{
              public boolean isReplenishNeeded(DarkStore ds){
                  //logic code 
                  return true;
              }
              public boolean perfromReplenish(DarkStore ds){
                  //logic code 
                  return;
              }
          }
