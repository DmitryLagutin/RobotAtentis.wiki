Итак, вы скачали проект и открыли его в среде разработки (скорее всего это Visual Stidio).
Далее вам необходимо внести свои настройки в поля класса InfoDataIn.

**Пример:**

    public static class InfoDataIn
    {
        public static Slot data_slot;
        public static Slot trans_slot; 
        public static string Server = "213.181.16.52"; //<-------!!! /Здесь вы вписываете адрес сервера/
        public static string Login = "forts344";       //<-------!!! /Здесь вы вписываете логин торгового счёта/
        public static string Password = "VNVJSHE";     //<-------!!! /Здесь вы вписываете пароль торгового счёта/
        public static int Port = 7800;                 //<-------!!! /Здесь вы вписываете порт сервера/

        public static string SecBoard_Si = "Si";       //<-------!!! /Здесь вы вписываете обозначение инструмента/
        public static string SecCode_Si = "Si-6.18";   //<-------!!! /Здесь вы вписываете тикэр инструмента/

        public static string SecBoard_Ri = "RTS";
        public static string SecCode_Ri = "RTS-6.18";
        //---------------------------------------------------------------------------------------
        public static bool RobotWork = false;
        public static DataTable OrderBook_Si = null;
        public static DataTable OrderBook_Ri = null;
        public static DataTable Orders = null;
        // Возвращенный стакан Si
        public static DataOrderBook[] bq_Si = { new DataOrderBook() { Price = 0, Quantity = 0 } };
        public static DataOrderBook[] sq_Si = { new DataOrderBook() { Price = 0, Quantity = 0 } };
        // Возвращенный стакан Ri
        public static DataOrderBook[] bq_Ri = { new DataOrderBook() { Price = 0, Quantity = 0 } };
        public static DataOrderBook[] sq_Ri = { new DataOrderBook() { Price = 0, Quantity = 0 } };
        public static Table table_Sec;
        public static Table Si_OrderBook;
        public static Table Ri_OrderBook;
        public static Table table_Orders;
        public static string ACCOUNT, BROKERREF, SERVERTYPE;
        public static IList<double> ARRAY = new List<double>();
    }
