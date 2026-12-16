COURIER MANAGEMENT SYSTEM  (Java console application, NetBeans project layout)

Group members
  Muhammad Musab       26sp-024-se   Courier class
  Daniyal Khan         26sp-021-se   DomesticCourier
  Abdul Rafay Hamdani  26sp-017-se   InternationalCourier
  Zain                 26sp-31-se    Main class (menu, tracking, file handling)

Folder structure
  src/couriermanagementsystem/
      Courier.java                 parent class (fields, getters, setStatus validation)
      DomesticCourier.java         extends Courier  (Rs. 100 / kg)
      InternationalCourier.java    extends Courier  (Rs. 300 / kg)
      InvalidCourierException.java custom checked exception
      CourierManagementSystem.java main class (menu, tracking, save/load)
  courier_data.txt                 sample data file (use menu option 6 to load it)

How to run
  NetBeans : File > Open Project > select this folder (or create a Java project
             named CourierManagementSystem and copy the files into its package),
             then Run. Keep courier_data.txt in the project root folder.
  Terminal : javac -d bin src/couriermanagementsystem/*.java
             java -cp bin couriermanagementsystem.CourierManagementSystem
             (run from this folder so courier_data.txt is found)
