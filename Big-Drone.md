This page details how we built the Big Drone

## Materials

| Part                 | Specs/Model                                 | Brand        |
| :----------------:   |:-------------:                              | :-----:      |
| Microprocessor       | Raspberry Pi 4 Model B                      | Raspberry Pi |
| Frame                | F450                                        |   Young RC   |
| Motors               | A2212, 1400KV brushless                     |    QWinOut   |
| ESCs                 | 30A, 2-4S brushless                         |    QWinOut   |
| Battery              | 5200mAh, 4S, 100C, LiPo w/ EC5 connector    | Zeee         |
| Flight Controller    | Crazyflie 2.1, BigQuad Deck, Flowdeck V2    | Bitcraze     |
| Camera               | Realsense D415                              | Intel        |
| Buck Converter       |                                             |              |



## Mounts

We designed mounts for the Crazyflie w/ the BigQuad and Flow decks, the Crazyflie Bolt, the Realsense camera, and the Raspberry Pi. The Crazyflie setup was mounted below the power distribution board because the Flowdeck requires a clear view of the ground. The Realsense was mounted below the power distribution board on the front of the drone. The Pi was mounted on top of the drone. The Realsense mount was 3D printed with an Ender 3, and the other mounts were laser cut from 1/8" acrylic.

## Wiring

The power distribution board has five positive and negative pads. There is one at each corner for the ESCs and one on the side for the battery. We soldered an XT30 connector to the four corners, with an additional XT30 connector at two of the pads for the buck converter and the Crazyflie Bolt. We soldered an EC5 connector to the fifth pads for the battery.