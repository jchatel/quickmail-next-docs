# Rotating an API Key

Rotating an API key generates a new key value for an existing key. Use it when a key may have been exposed or as part of regular credential hygiene.

> **Note:** The current key stops working immediately. Update every integration that uses it with the new key right away. This action cannot be undone.

## For Agency Accounts

1. From the Agency dashboard, click the **Settings** icon at the bottom of the left sidebar. The **General** tab opens.
2. Scroll to the **API keys** section and click the key you want to rotate. Its settings open on the right.

![API keys list with the key to rotate](../images/rotate-api-key-01-list.png)

3. Click the **⋮** menu at the top right of the panel and choose **Rotate credentials**.

![API key panel with the menu open and Rotate credentials option](../images/rotate-api-key-02-menu.png)

4. In the **Rotate API key credentials** window, click **Rotate credentials** to confirm.

![Rotate API key credentials confirmation window](../images/rotate-api-key-03-confirm.png)

The new key now shows in the **API key** field. Copy it and update your integrations.

![API key panel showing the new key](../images/rotate-api-key-04-new-key.png)

## What Stays the Same

The key keeps its name, client access, and other settings. Only the key value changes.

## Related Articles

- [Creating an API Key](https://help.quickmail.com/integrations/creating-an-api-key/)
- [Setting Up API v2](https://help.quickmail.com/integrations/setting-up-api-v2/)
