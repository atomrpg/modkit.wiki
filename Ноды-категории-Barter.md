Данная категория нод отвечает за торговлю с персонажем.

> **BarterBegin** - начать торговлю с персонажем. (Обычно вставляется в ноду Answer)

> **BarterDiscount** - даёт определённый процент скидки у торговца на весь товар.

> **BarterPrepareCustom** - нода вызывает окно бартера с указанным inventoryObject (Например, если указать $VEHICLE$, то появится окно бартера с машиной)

`public class BarterPrepareCustomNode : StateNode
{
    public string inventoryObject = "";

    public override void Start()
    {
        Inventory inventory = null;

        if (inventoryObject == "$VEHICLE$") //TODO: temp souliton, move to generic parse
        {
            inventory = Game.World.Vehicle.Inventory;
        }
        else
        {
            GameObject go = GameObject.Find(inventoryObject);

            ChestComponent chest = go.GetComponent<ChestComponent>();
            if (chest)
            {
                inventory = chest.chest.Inventory;
            }
        }

        Game.World.HUD.Barter.Prepare(Game.World.Player.CharacterComponent.Character.Inventory, inventory, false, 0);
    }

    protected override void OnUpdate()
    {
        if(!Game.World.HUD.Barter.IsShow())
        {
            DoneAll();
        }
    }

    public override void Serialize(JSon.JNode node)
    {
        node["inventoryObject"] = new JSon.JData(inventoryObject);
        base.Serialize(node);
    }

    //
    public override void Deserialize(JSon.JNode node)
    {
        if (node["inventoryObject"] != null)
        {
            inventoryObject = node["inventoryObject"].AsString;
        }
        base.Deserialize(node);
    }
}`