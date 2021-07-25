## Documentation

This section is the documentation of the animation scripting system.

All functions except those in the Model interface that have return values will not return undefined or null. When the required item / effect does not exist, an empty instance will be returned. You can invoke isEmpty() on them to check if they are empty or not.

#### The Entity Interface

```javascript
function getLimbSwing(): number    // deprecated
function getAnimPosition(): number
// Get animation position.

function getLimbSwingAmount(): number    // deprecated
function getAnimSpeed(): number
// Get animation speed.

function getAge(): number
// Get ticks count since entity spawn.

function getHeadYaw(): number
// Get entity head yaw.

function getHeadPitch(): number
// Get entity head pitch.

function getPartial(): number
// Get the render progress from last tick to current tick [0 - 1).

function getScale(): number
// Get the current scale (The one that can be adjusted in CPM Gui).


function getHealth(): number
// Get entity health.

function getMaxHealth(): number
// Get entity maximum health.

function getFoodLevel(): number
// Get entity food level (If not player, return 0).

function getSaturationLevel(): number
// Get entity saturation level (If not player, return 0).

function getHurtTime(): number
// Get remaining time for entity to render red. If not hurt, return 0.

function getPosX(): number
function getPosY(): number
function getPosZ(): number
// Get entity position.

function getMotionX(): number
function getMotionY(): number
function getMotionZ(): number
// Get entity motion.

function getBodyYaw(): number
// Get entity body yaw.

function getSwingProgress(): number
// Get swing item progress.

function getPose(): string
// Get entity pose. This returns the pose defined by Minecraft, all possible values are:
// standing
// crouching (or sneaking in previous versions)
// sleeping
// swimming (also for crawling when moving in 1 block height spaces)
// elytra_flying
// trident_attacking
// dying


function isAlive(): boolean
// Is entity alive.

function isBurning(): boolean
// Is entity on fire.

function isGlowing(): boolean
// Is entity glowing.

function isHurt(): boolean
// Is entity hurt (same with getHurtTime() > 0).

function isInLava(): boolean
// Is entity in lava.

function isInWater(): boolean
// Is entity in water.

function isInvisible(): boolean
// Is entity invisible.

function isOnGround(): boolean
// Is entity on ground.

function isRiding(): boolean
// Is current entity riding another entity.

function isSneaking(): boolean    // deprecated
function isCrouching(): boolean
// Is entity crouching.

function isSprinting(): boolean
// Is entity sprinting.

function isWet(): boolean
// Is entity in water or in rain.

function isCustomKeyDown(index: number): boolean
// Is custom keys pressed by player. There are 16 custom keys currently. Index start from 0.


function getMainHandItem(): ItemStack
// Get item in main hand.

function getOffHandItem(): ItemStack
// Get item in off hand.

function getRightHandItem(): ItemStack
// Get item in right hand.

function getLeftHandItem(): ItemStack
// Get item in left hand.

function getHelmetItem(): ItemStack
// Get helmet item.

function getChestplateItem(): ItemStack
// Get chestplate item.

function getLeggingsItem(): ItemStack
// Get leggings item.

function getBootsItem(): ItemStack
// Get boots item.

function getInventoryItem(index: number): ItemStack
// Get inventory item. Index ranges from 0 to 35. 0 - 8 means hotbar.


function getPotionEffect(effectName: string): PotionEffect
// Get current potion effect. Effect names are the same with their resource locations.
```

#### The Model Interface

```javascript
function getBone(name: string): Bone
// Get the bone with given name.

function getTexture(partName: string): string
// Get texture used by given model part.

function setTexture(partName: string, textureName: string): void
// Set texture of given model part.

function getParticle(particleName: string): Particle
// Get the particle instance with given name.

function getItemModel(itemName: string): ItemModel
// Get the item model instance with given name.

function isFirstPerson(): boolean
// Is rendering first person.
```

#### The Bone Interface

```javascript
function getParent(): Bone
// Get parent bone.

function getPositionX(): number
function getPositionY(): number
function getPositionZ(): number
// Get bone position.

function getRotationX(): number
function getRotationY(): number
function getRotationZ(): number
// Get bone rotation.

function getScaleX(): number
function getScaleY(): number
function getScaleZ(): number
// Get bone scale.

function getColorR(): number
function getColorG(): number
function getColorB(): number
function getColorA(): number
// Get bone color.

function isVisible(): boolean
// Is bone invisible.

function setPositionX(value: number): void
function setPositionY(value: number): void
function setPositionZ(value: number): void
function setPosition(x: number, y: number, z: number): void
// Set bone position.

function setRotationX(value: number): void
function setRotationY(value: number): void
function setRotationZ(value: number): void
function setRotation(x: number, y: number, z: number): void
// Set bone rotation.

function setScaleX(value: number): void
function setScaleY(value: number): void
function setScaleZ(value: number): void
function setScale(x: number, y: number, z: number): void
// Set bone scale.

function setColorR(value: number): void
function setColorG(value: number): void
function setColorB(value: number): void
function setColorA(value: number): void
function setColor(r: number, g: number, b: number, a: number): void
// Set bone color.

function setVisible(value: boolean): void
// Set bone visibility

function physicalize(elasticity: number, stiffness: number, damping: number,
                     friction: number, gravity: number): void
// Apply physics effects on this bone. See the last chapter of Modeling section for reference.
```

#### The Particle Interface

```javascript
function getTexture(): string
// Get used texture.

function setTexture(texture: string): void
// Set texture.

function getBone(): Bone
// Get attached bone.

// Below are the getters and setters of all particle properties.
function getPositionRangeX(): number
function getPositionRangeY(): number
function getPositionRangeZ(): number
function getDirectionRange(): number
function getMinAngle(): number
function getMaxAngle(): number
function getMinSpeed(): number
function getMaxSpeed(): number
function getMinRotationSpeed(): number
function getMaxRotationSpeed(): number
function getMinLifeSpan(): number
function getMaxLifeSpan(): number
function getDensity(): number
function getMinColorR(): number
function getMaxColorR(): number
function getMinColorG(): number
function getMaxColorG(): number
function getMinColorB(): number
function getMaxColorB(): number
function getMinColorA(): number
function getMaxColorA(): number
function getMinSize(): number
function getMaxSize(): number
function getGravity(): number

function isCollide(): boolean

function setPositionRangeX(value: number): void
function setPositionRangeY(value: number): void
function setPositionRangeZ(value: number): void
function setDirectionRange(value: number): void
function setMinAngle(value: number): void
function setMaxAngle(value: number): void
function setMinSpeed(value: number): void
function setMaxSpeed(value: number): void
function setMinRotationSpeed(value: number): void
function setMaxRotationSpeed(value: number): void
function setMinLifeSpan(value: number): void
function setMaxLifeSpan(value: number): void
function setDensity(value: number): void
function setMinColorR(value: number): void
function setMaxColorR(value: number): void
function setMinColorG(value: number): void
function setMaxColorG(value: number): void
function setMinColorB(value: number): void
function setMaxColorB(value: number): void
function setMinColorA(value: number): void
function setMaxColorA(value: number): void
function setMinSize(value: number): void
function setMaxSize(value: number): void
function setGravity(value: number): void

function setCollide(value: boolean): void
```

#### The Item Model Interface

```javascript
function getBone(): Bone
// Get attached bone.

function getItem(): string
// Get item id.

function setItem(itemId: string): void
// Set item id.

function isEnchanted(): boolean
// Is item enchanted.

function setEnchanted(value: boolean): void
// Set item enchanted.
```

#### The Item Stack Interface

```javascript
function isEmpty(): boolean
// Is empty.

function getItem(): string
// Get item id.

function getCount(): number
// Get item count.
```

#### The Potion Effect Interface

```javascript
function isEmpty(): boolean
// Is empty.

function getAmplifier(): number
// Get effect amplifier.

function getDuration(): number
// Get effect duration.
```

