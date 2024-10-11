Some words are used in Wynntils with a very specialized meaning. Most of them map to corresponding terms in Wynncraft (e.g. "Quest", "Potion", "Ingredient"), but in some cases a suitable term was missing in Wynncraft, or we needed terms to describe the inner workings of Wynntils.

Please try to stick to these words when talking about these concepts, and conversely, try to avoid using these words if talking about something else.

* **ActionBar** - Refers to the vanilla GUI text element set by GameInfo updates.

* **Command** - Adds a client-side Minecraft chat command.

* **Component** - A core building block of Wynntils. It could be any of a Handler, Manager, Model or Service.

* **Consumer** - Consumers uses our Components to provide actual gameplay benefits to the users. They make up the user-visible part of the mod, and consists of Commands, Features, Functions, Overlays and Screens.

* **Container** - A Container is any vanilla GUI that shows a container interface. Containers in Wynncraft can be either pure GUIs (like the various Trade Market Containers), or a "real" container (such as a loot chest).

* **Embellishment** - (for Features) Functionality that provides just cosmetic flair.

* **Event** - A subtype of the NeoForged bus Event class, which is used primarily to communicate between mixins and the rest of the mod, but also sometimes from Components such as Models or Managers.

* **Feature** - A single, modular feature that Wynntils provides that can be enabled or disabled. 

* **Function** - A class implementing functions that can be used in e.g. overlays.

* **GameItem** - A GameItem is a WynnItem which represent an item you can interact with in Wynncraft, and store in your inventory or bank (cf. GuiItem).

* **GuiItem** - A GuiItem is a high-level representation of certain Container GUIs, which you cannot take out from the GUI, e.g. the items representing individual servers in the lobby compass menu (cf. GameItem).

* **Handler** - Handlers span the bridge between Minecraft and Wynncraft. They manage a certain
  aspect of Minecraft functionality, and with some Wynncraft knowledge, they distribute
  the MC content to the actual Wynncraft models. A handler is needed when there is not a
  clear 1-to-1 relationship between Minecraft components and models.

* **Item** - An Item just refers to the vanilla core item functionality, typically represented by an ItemStack in the code (cf. WynnItem).

* **KeyBind** - Binding a specific key press to Wynntils functionality, with the key visible in Vanilla key settings.

* **Label** - A Label is a text display, like a name tag, that appears in the Wyncraft world. 

* **Location** - An (x, y, z) triple, with integer terms, typically used to describe a block coordinate (cf. Position).

* **Manager** - Managers constitute the core functionality of Wynntils. They provide the framework
  of the entire mod, but does not have any knowledge about Wynncraft specific details
  nor any specialized services.

* **Model** - Models are our representation of the Wynncraft world, game state and Wynncraft
  metadata. In general, any non-trivial interesting aspect of Wynncraft that is
  provided through vanilla Minecraft elements, should be parsed and provided by
  a Model.

* **Notification** - A short message, channeled through the NotificationManager, and typically displayed in the Notification overlay for a brief moment.

* **Overlay** - A GUI element that can be put on top of the normal vanilla gameplay screen.

* **Position** - An (x, y, z) triple, with real-valued (non-integer) terms, typically used to describe the whereabouts of an entity (cf. Location).

* **Property** - A Java system property of the form `-Dwynntils.<ownerManagerName>.<propertyPath>`, used for more esoteric tweaking or debugging.

* **Redirect** - (for Features) Functionality that converts chat messages to Notifications.

* **ScoreboardSegment** - Wynncraft uses the vanilla scoreboard system to display relevant information in chunks, e.g. the next step of the current quest. Each such chunk is a ScoreboardSegment.

* **Screen** - A GUI screen that hides the normal vanilla gameplay screen.

* **Service** - Services provide support to consumers for anything that is not specifically
  related to the Wynncraft model, either since it is an external service
  (3rd party library, or system/environment interaction), or since it is something
  that we augment the Wynncraft world with, but the Wynncraft servers has no knowledge
  about. In other words, this is a "misc" category, where everything consumers need
  that is neither a manager, handler or manager can be placed.

* **Social** - A common name to refers to the two kinds player groups supported in Wynncraft (Parties and Guilds).

* **StyledText** - The Wynntils internal representation of formatted Minecraft strings. It should be used instead of the vanilla Component in all internal Wynntils usage, since it has a more stable and reliable API for our needs.

* **WynnItem** - A WynnItem is a representation of the aspects of an in-game item that is relevant for gameplay, e.g. a weapon with its various stats. A WynnItem does not per se know anything about the underlying ItemStack that is used to represent it (cf. Item, GameItem, GuiItem).

