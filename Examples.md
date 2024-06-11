    IVGame.Console.RegisterCommand(this, "sethealth",
    (string[] args) =>
    {
        if (args.Length < 2)
        {
            IVGame.Console.PrintWarning("add argument 1 and 2");
        }
        else
        {
            float health = float.Parse(args[1]);
            int unk = int.Parse(args[2]);

            playerPedNEW.SetHealth(health, unk);
        }
        IVGame.Console.PrintWarning("sethealth called: " + args.Length);
    });


***

 IVGame.Console.RegisterCommand(this, "moove",
  (string[] args) =>
  {
      if (args.Length < 2)
      {
          IVGame.Console.PrintWarning("add argument 1");
      }
      else
      {
          float data = float.Parse(args[1]);


          playerPedNEW.PedMoveBlendOnFoot.MoveState = data;
      }
      IVGame.Console.PrintWarning("sethealth called: " + args.Length);
  });

***



