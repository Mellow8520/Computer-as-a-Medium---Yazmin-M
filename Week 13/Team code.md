# 
Reese W. 

using TMPro;
using UnityEngine;
using System.Collections;
public class Dialogue : MonoBehaviour
{
    public TextMeshProUGUI dialogueText;
    public string[] dialogues =
    {
"Hello, Santa!",
"We are behind on presents because Krampus is attacking us!",
"Please help us"
};

void Start()
    {
    }
    void Update()
    {
    }
    void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            StartCoroutine(ShowDialogue());
        }
    }
    IEnumerator ShowDialogue()
    {
        for (int i = 0; i < dialogues.Length; i++)
        {
            dialogueText.text = dialogues[i];
            yield return new WaitForSeconds(3f);
        }
        dialogueText.text = "";
    }
} 

Klaudia L. 
using UnityEngine;

public class HotCocoaSpawner : MonoBehaviour
{
    public GameObject hotCocoaHealthPackPrefab;
    public Transform[] spawnPoints;

    private void Start()
    {
        if (hotCocoaHealthPackPrefab == null)
        {
            Debug.LogWarning("Drag the hot cocoa prefab into the spawner.", this);
            return;
        }

        if (spawnPoints == null || spawnPoints.Length == 0)
        {
            Debug.LogWarning("Add the three hot cocoa spawn points.", this);
            return;
        }

        int index = Random.Range(0, spawnPoints.Length);
        Transform spawnPoint = spawnPoints[index];

        if (spawnPoint == null)
        {
            Debug.LogWarning("One of the hot cocoa spawn point slots is empty.", this);
            return;
        }

        Instantiate(hotCocoaHealthPackPrefab, spawnPoint.position, Quaternion.identity);
    }
}
