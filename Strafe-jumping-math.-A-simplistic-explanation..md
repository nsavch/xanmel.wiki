Note: this is is an (over)-simplified explanation, lacking any mathematical strictness. If you are familiar with vectors and operations with them, skip first three sections. 

## Vectors

The most basic concept for this article is the definition of vector. Vector is something that has size (absolute value) and direction. For example, speed is a vector - it has a numerical value (like 60 mph) and a direction where the thing moves. Values without directions are called scalars. For example, weight is a scalar, while it has a numerical value it's not directed anywhere.

## Vector addition

Vectors can be added one to another. A sum of vectors is another vector, pointing between the two summed vectors. The absolute value of the result depends on the values of items and the angle between them. The lower the angle is, the bigger will be the value of the result.

Imagine a heavy box which you and your friend are pushing. If you both push it in one direction, the forces which you apply will just sum up. If you push into different directions, then the resulting force will be lower and will be directed in the middle between the applied directions.

> Fig 1. A graphical representation of a vector sum. Vectors a and b added one to another
>
> ![](https://portal.exe.pub/maps/strafe-jumping/fig1.png)

## Vector components (projections)

Imagine a situation when you are going to a grocery store. Suddenly you notice a pretty girl, and change your direction towards her. Let's think if you are still getting closer to the store, and how fast are closing to (or moving away from) it.

If the girl and the store are located at the same direction, then of course the speed of your approach to the store won't change. But if there is an angle between the direction to the girl and the direction to the store, then your speed towards the store will decrease. If the angle is 90 degrees, then you won't be closing to the store at all, and if the angle is more than 90 degrees then you'll walk away from the store.

> Fig 2. Projecting a speed vector to another direction. If the angle between the original direction, and the projection direction is low, then the value of the projected vector is almost the same as the value of the original vector. If the angle is high, then the value of the projection will be almost zero. 
>
> ![](http://xon.teichisma.info/maps/strafe-jumping/fig2.png)

## Velocity and acceleration

As we mentioned earlier, speed is a vector. It has a value and a direction. So there are two ways of how the speed can be changed - direction change and value change. Both the direction and the value can be changed at the same time, or one of them can stay the same. The difference of the speed change per some time period is called acceleration. As the acceleration has its own direction and value, it's also a vector. So knowing the initial speed and the acceleration we can easily calculate the resulting speed using the vector sum operation we defined earlier:

> Adding some acceleration. Note that the resulting speed v' turned bit right compared to the original speed v. This means that the moving thing won't go straight, but start turning.
>
> ![](http://xon.teichisma.info/maps/strafe-jumping/fig3.png)

## Vectors in Quake

Each quake character has its own speed. As you could guess, the speed is a vector, because the player can move in any direction he wants. Also the speed constantly changes, so the player has got a vector acceleration as well. Also there is a looking direction of each player, which isn't the same as the speed direction. You can look around while flying without changing your speed. Note, that the looking direction isn't a vector, it has no value, just a direction.

The looking direction is controlled by the mouse, the acceleration is controlled by the WASD keys. The speed isn't directly controlled by the player, but rather calculated using the provided acceleration and looking direction.

HERE GOES STRAIGHT ACCEL
HERE GOES 90-degree strafe ACCEL
HERE GOES 45 degree strafe ACCEL
HERE GOES BACKWARDS ACCEL

## Restrictions of the Quake Engine

The Quake Engine has a very interesting system of movement restrictions. It never checks the absolute value of the speed, but it restricts the acceleration. Acceleration can only be applied if the speed in the direction of acceleration is less than 320 qu/s. Let's see some examples of that.

HERE GOES W-bunny hopping example

HERE GOES WRONG ANGLE STRAFING EXAMPLE

HERE GOES PROPER ANGLE STRAFING EXAMPLE

## Exploiting the restrictions

Well, shouldn't be it obvious how the restriction can be exploited? The idea is to apply your acceleration into a proper direction, to keep the velocity projection on the acceleration direction below 320 qu/s. How to maintain such an acceleration is a topic of further discussion.
