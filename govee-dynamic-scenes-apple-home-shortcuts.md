# Govee Dynamic Scenes in Apple Home with Siri Shortcuts (Updated)

**Support my work:** https://buymeacoffee.com/marktiddy

📺 Original video: https://www.youtube.com/watch?v=YjE0ueL6XIg

Apple Home can only set Govee lights to a static colour. With these Siri Shortcuts and an Apple Home automation, your lights switch straight to one of Govee's moving scenes (for example "Christmas Tree") whenever Apple Home turns them on.

> **Updated December 2026:** Govee has changed its API since the video was made. If your shortcut now returns `value is invalid`, `service is busy please try again later` or `scene not exists`, see [What's changed since the video](#whats-changed-since-the-video). You'll need to update your Home automation as described below.

---

## What's changed since the video

| In the video | What you need to do now |
| --- | --- |
| You copied **one ID** for the scene from the scenes list. | Each scene now has **two numbers**, `paramId` and `id`, and you need both. |
| `value` was a single **Text** field. | `value` must be a **Dictionary** holding `paramId` and `id`, and both must be set to **Number**. |
| You got the SKU and MAC address from the Govee app. | You can still do that, or run the new **Govee - Get Devices** shortcut, which lists both for every device. |

### Errors you might see

| Error from Govee | Cause | Fix |
| --- | --- | --- |
| `value is invalid` | `value` is still the old single number or text. | Change `value` to a Dictionary containing `paramId` and `id`. |
| `service is busy please try again later` | `paramId` and `id` are set to **Text**. The response shows them in quotes, e.g. `"14105"`. | Change both to **Number**. |
| `scene not exists` with `paramId: 0, id: 0` | The Number fields are empty. **When you change a field's type in Shortcuts, its contents are cleared.** | Type the two numbers back in. |
| `scene not exists` with real numbers | The numbers came from a different light model, or `paramId` and `id` have been swapped. | Run **Govee - Get Scenes** again for this exact light. |

---

## Download the shortcuts

| Shortcut | What it does |
| --- | --- |
| [Govee - Get Devices](shortcuts/govee/Govee%20-%20Get%20Devices.shortcut) | Lists your Govee devices with their `sku` and `device` ID. |
| [Govee - Get Scenes](shortcuts/govee/Govee%20-%20Get%20Scenes.shortcut) | Lists every dynamic scene for one light, with the `paramId` and `id` for each. |
| [Govee - Run Scene](shortcuts/govee/Govee%20-%20Run%20Scene.shortcut) | Switches the light to your chosen scene. This is the action you copy into your Apple Home automation. |

On GitHub, open each file and tap **Download** (the ⬇️ icon), then open it on your iPhone or Mac to add it to Shortcuts. The shortcuts contain placeholders (`YOUR KEY`, and in two of them `DEVICESKU` and `DEVICE ID`). Replace them with your own details before you run it.

## What you'll need

- A Govee light with Wi-Fi that supports dynamic scenes, already added to Apple Home (for example via Matter).
- A Govee API key.
- A home hub (Apple TV, HomePod or iPad) so the Home automation can run.

## 1. Get your Govee API key

1. In the Govee Home app, tap **Profile**, then the **cog** in the top right.
2. Tap **Apply for API Key**, fill in the form and accept the terms.
3. The key arrives by email, usually within a few minutes.

Keep the key private. If it's ever shown on screen, in a screenshot or in a video, apply for a new key, which replaces the old one.

## 2. Find your SKU and device ID: "Govee - Get Devices"

1. Open **Govee - Get Devices** in Shortcuts to edit it.
2. In the **Get Contents of URL** action, expand **Headers** and replace `YOUR KEY` with your API key.
3. Run the shortcut.
4. In the response, find your light by its `deviceName` and make a note of:
   - `sku`: the model number, e.g. `H70C4`
   - `device`: the device ID, e.g. `12:E7:C5:75:C6:0E:2B:6D`

You can also find these in the Govee app: open the light, tap the **cog** and scroll down to **Device Info**. Use the **Product Model** and the **MAC address**. The shortcut is quicker, and it removes any doubt about the right format.

Behind the scenes, this sends a **GET** request to `https://openapi.api.govee.com/router/api/v1/user/devices` with your `Govee-API-Key` header.

## 3. Find your scene's two numbers: "Govee - Get Scenes"

1. Open **Govee - Get Scenes** to edit it.
2. Replace `YOUR KEY` in the headers with your API key.
3. Expand **Request Body → payload** and replace:
   - `DEVICESKU` with your `sku`
   - `DEVICE ID` with your `device`
4. Run the shortcut.
5. In the response, search for the name of the scene you want (e.g. `Christmas Tree`). Just below the name is its `value` with **two** numbers:

```json
{
  "name": "Christmas Tree",
  "value": {
    "paramId": 22752,
    "id": 14105
  }
}
```

Make a note of both `paramId` and `id`. This is the main change from the video, which only used one ID. If the response is hard to read, paste it into https://jsonformatter.org.

> Scene numbers are different for each light model. If you have more than one model, run this shortcut separately for each one.

<details>
<summary>What's inside "Get Scenes" (if you'd rather build it yourself)</summary>

**Get Contents of URL**

- URL: `https://openapi.api.govee.com/router/api/v1/device/scenes`
- Method: **POST**
- Headers: `Content-Type` = `application/json`, `Govee-API-Key` = *your key*
- Request Body: **JSON**

```json
{
  "requestId": "uuid",
  "payload": {
    "sku": "H70C4",
    "device": "12:E7:C5:75:C6:0E:2B:6D"
  }
}
```

</details>

## 4. Test the scene: "Govee - Run Scene"

1. Open **Govee - Run Scene** to edit it.
2. Replace `YOUR KEY`, `DEVICESKU` and `DEVICE ID` as before.
3. Expand **payload → capability → value** and enter your `paramId` and `id`. Both fields must be set to **Number**.
4. Run it. Your lights should switch to the scene, and the response should include `"status" : "success"`.

## 5. Run the scene automatically: Apple Home automation

This automation sends the same request as **Govee - Run Scene** whenever your lights come on. The Home app can't run your own shortcuts, so the action has to be rebuilt inside the automation. Keep **Govee - Run Scene** open on another device so you can copy each value across.

1. Open the **Home** app, tap **+** and choose **Add Automation**.
2. Choose **An Accessory is Controlled**, pick your Govee light and select **Turns On**.
3. Tap **Next**, scroll to the bottom and tap **Convert to Shortcut**.
4. Delete the action that's already there and add **Get Contents of URL**:

- URL: `https://openapi.api.govee.com/router/api/v1/device/control`
- Method: **POST**
- Headers:

  | Key | Value |
  | --- | --- |
  | `Content-Type` | `application/json` |
  | `Govee-API-Key` | *your API key* |

- Request Body: **JSON**

  | Key | Type | Value |
  | --- | --- | --- |
  | `requestId` | Text | `1` |
  | `payload` | Dictionary | *(3 items)* |
  | ↳ `sku` | Text | *your SKU* |
  | ↳ `device` | Text | *your MAC address* |
  | ↳ `capability` | Dictionary | *(3 items)* |
  | &nbsp;&nbsp;&nbsp;↳ `type` | Text | `devices.capabilities.dynamic_scene` |
  | &nbsp;&nbsp;&nbsp;↳ `instance` | Text | `lightScene` |
  | &nbsp;&nbsp;&nbsp;↳ `value` | **Dictionary** | *(2 items)* |
  | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↳ `paramId` | **Number** | *your paramId* |
  | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↳ `id` | **Number** | *your id* |

> ⚠️ **Set each field's Type *first* and enter the value afterwards.** Changing a field's type in Shortcuts clears what you've typed, and an empty Number field gets sent as `0`.

This sends the following request:

```json
{
  "requestId": "1",
  "payload": {
    "sku": "H70C4",
    "device": "12:E7:C5:75:C6:0E:2B:6D",
    "capability": {
      "type": "devices.capabilities.dynamic_scene",
      "instance": "lightScene",
      "value": {
        "paramId": 22752,
        "id": 14105
      }
    }
  }
}
```

5. Tap **Done**, then **Done** again to save the automation.

Note: the Home app on the Mac may crash when you open the nested dictionaries. If it does, edit the automation on your iPhone instead.

## 6. Check it works

A successful response from **Govee - Run Scene** looks like this:

```json
{
  "code": 200,
  "msg": "success",
  "capability": {
    "type": "devices.capabilities.dynamic_scene",
    "instance": "lightScene",
    "value": { "paramId": 22752, "id": 14105 },
    "state": { "status": "success" }
  }
}
```

Check that `paramId` and `id` appear **without quotes**. If they're in quotes, they're still set to Text.

Once that works, turn the light off and on again in Apple Home. It should go to its static colour and then switch to your scene a second or two later.

## Troubleshooting

- **The scene briefly shows a static colour first.** This is expected. Apple Home turns the light on, and then the automation sends the scene through Govee's cloud.
- **It works sometimes but not always.** Govee limits how many API calls you can make, and its cloud occasionally times out. Avoid triggering the automation over and over in a short time.
- **Nothing happens at all.** Check that your home hub is online. Home automations run on the hub, not on your phone.
- **Want a scene you made yourself in the app?** DIY scenes use `instance: diyScene` and a single **Number** value. Look these up at `/router/api/v1/device/diy-scenes` using the same request body as **Govee - Get Scenes**.

## Useful links

- Govee developer docs (scenes): https://developer.govee.com/reference/get-light-scene
