# Code Conventions
***
## Onze code conventions:

### Comments in de code over wat elke sectie doet:

```//Functie om te flippen en de voorkant van de kaart te laten zien\\

public void OnMouseDown() {
        if (cardBack.activeSelf && controller.canReveal) {    
            cardBack.SetActive(false);
            controller.CardRevealed(this);    
        }
    }
```  

### Het gebruik van access modifiers:

``` 
# # public class PlayerScript : MonoBehaviour
{
    [SerializeField] private int speed;

    public int score = 0;
    public GameManager game_manager;
    public NutMenuManager menu_manager;
```

### Het gebruik van Pascal case en Camel case:

```
 RaycastHit2D hit = Physics2D.Raycast(Camera.main.ScreenToWorldPoint(Input.mousePosition), Vector2.zero);
            if (hit.transform.CompareTag("Puzzle"))
            {
                // kijkt of je puzzel stukje op de goede plek ligt in de puzzel
                if (!hit.transform.GetComponent<PuzzlePieces>().InRightPosition)
                {
                    SelectedPiece = hit.transform.gameObject;
                    SelectedPiece.GetComponent<PuzzlePieces>().Selected = true;
                }
            }
```
