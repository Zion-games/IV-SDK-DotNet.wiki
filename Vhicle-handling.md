```
        private void Main_ProcessAutomobile(UIntPtr vehPtr)
        {
            IVVehicle veh = IVVehicle.FromUIntPtr(vehPtr);

            if (veh != null)
            {
                IVGame.Console.Print("Vehicle: " + veh.GetType().FullName);
            }
        }
```