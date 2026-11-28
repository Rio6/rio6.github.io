# LOX-Ethanol Rocket Engine with Thrust Vector Control {title}
## 2025-04-11 {date}
![banner](img/fydp/banner.jpg =100%x*)

 Every year, the graduating member of Waterloo Rocketry would build an
 experimental project for the team. This year, we are building a liquid oxygen
 ethanol rocket engine with a thrust vector control.
 The [full design report](res/img/fydp/FYDP_2025_Final_Report.pdf) includes the
 design detail of the entire project. The main contribution I had were:

## Engine Test Stand
The main task I worked on was to design a test stand that holds the engine during engine tests. In addition, it needs to divert the engine exhaust sideways without tipping over as well as taking engine thrust measurement. The main frame and the flame diverter holder is designed with SolidWorks weldments, then MIG welded together and spray painted myself. Two load cells are used to measure engine thrust. To prevent the linear actuators taking loads and skewing the measurement, the engine gimbal and actuator are mounted on an aluminum plate before attaching to the load cells.

The main part of the flame diverter is made of a block refractory concrete that the team already has, with additional fire bricks on the side to reduce the amount of hot exhaust going sideways. The concrete block is very heavy, which helps with keeping the test stand stationary during firing. At the same time, it makes it really hard to lift it to the slanted orientation we want. To solve it a handle is welded to the flame diverter holder so it can be pulled up by a ratchet strap. Adding a couple sandbags to it makes it unmovable by our tiny 5 kN engine. Two metal strips are used to hold down the fire bricks but looking back at the videos, it doesn't look like they did much and the bricks stayed in place anyways.
<center>
![thrust stand](img/fydp/thrust-stand.png =60%x*)
</center>

## Thrust vector control firmware  
The engine is moved with 2 linear actuators, angles are read back from 2 quadrature encoders, and the movement is controlled using a PIC16 microcontroller. While the PIC16 doesn't have a builtin quadrature encoder counter, I discovered from its datasheet that it contains a configurable logic cell (CLC)! While limited to only 1 layer of logic gates followed by a flip-flop, I managed to create two half-rate quadrature counter using them and some timers. A snippet of [the code](https://github.com/waterloo-rocketry/tvca_firmware) has the logic connection of the CLC and timers, and it's pretty neat that PIC16 can achieve this in hardware only. An interrupt-based solution would lose a few steps when rotation rate is high, while the hardware-based solution captured all of them.
```c
 * Quadrature decoder using CLC 1,2,3,4, TMR 1,3 and SMT 1,2
 *
 * REV-11-1271 has 2048 cycles per revolution requiring 11 bits, so the 8-bit
 * TMR 2,4,6 can't be used. Since each encoder requires 2 timers (one to count
 * up, one to count down), we need 4 timers in total for 2 encoders. Together
 * each encoder uses 2 CLC blocks, one of TMR 1,3,5, and one SMT.
 *
 * The configuation is shown as below, where the encoder count is the
 * difference between TMR and SMT counters.
 *
 *              D1S
 *  ┌─────┐   ┌─────┐     ┌────────────┐
 *  │ENC A├─┬─┤ OR  ├────►│>           │
 *  └─────┘ │ └─────┘     │            │
 *          │   D2S       │            │
 *          │ ┌─────┐     │            │     ┌───┐
 *          │ │ NOT ├────►│D          Q├────►│TMR│
 *          │ └─────┘     │            │     └───┘
 * ┌────────┘   D3S       │            │
 * │          ┌─────┐     │            │
 * │        ┌─┤ OR  ├────►│R           │
 * │        │ └─────┘     └────────────┘
 * │        │   D1S
 * │┌─────┐ │ ┌─────┐     ┌────────────┐
 * ││ENC B├─┴─┤ OR  ├────►│>           │
 * │└─────┘   └─────┘     │            │
 * │            D2S       │            │
 * │          ┌─────┐     │            │     ┌───┐
 * │          │ NOT ├────►│D          Q├────►│SMT│
 * │          └─────┘     │            │     └───┘
 * │            D3S       │            │
 * │          ┌─────┐     │            │
 * └──────────┤ OR  ├────►│R           │
 *            └─────┘     └────────────┘
 *
 * While TMR 1,3,5 has a 16-bit read mode that buffers TMRxH when TMRxL is
 * read, SMT does not have an automatic buffer like this. Therefore an internal
 * pin RB7 is used as SMT window input to manually buffer its count.
```
With the engine's rotation available in code, it can now control the actuators using PWM. Since this was done in the later part of the design process, only a simple PI controller was used to compensate for error caused by small-angle approximation and engine mass. But it still worked OK. The plots below shows how the engine moves in each axis from manual move commands.
<center>
![tvc plots](img/fydp/tvc-plots.png =70%x*)
</center>

## Ground Support Equipment
The existing Remote Launch Control System (RLCS) from the team needs to be modified to support the new cryogenic plumbing system. The control boards need to be reconfigured from motorized valve to all the new pneumatic valves we got. In addition we need to control more of them. Coming in the same package is making the operations procedures to verify each control are working before each test. We also need to verify safe states of all valves so that a power outage, communication failure, or pneumatic leaks doesn't accidentally fire the engine.

The client side of the RLCS system looks like this:
<center>
![RLCS client side](img/fydp/clientside.jpg =80%x*)
</center>

Beside electronics, I also machined some fittings to adapt from the weird scuba tank thread, and some couplers for cold flow testings. One fun thing I had to drill was the ball of a ball valve - we need to make sure liquid oxygen does not get trapped inside the ball and explode it. Clamping onto and drilling a hardened steel ball without scratching the sealing surface was hard, but I managed to do it with carbide milling bits in the end.
<center>
![cold flow part 1](img/fydp/coldflow-part1.jpg =45%x*)
![cold flow part 2](img/fydp/coldflow-part2.jpg =45%x*)
![fitting](img/fydp/fitting.jpg =50%x*)
</center>

## Video of Static Fire
You can see the engine fire from various angle on Youtube. The low temperature affected the liquid oxygen valve more than we expected so the engine was flame throwing for a few seconds before properly lighting up, but eventually we got a nice flame out of it while changing the direction.
<center>
<iframe width="560" height="315" style="width: 70%" src="https://www.youtube.com/embed/gwy0KF2xjIk?si=UfF2OFRjm_9s61S0" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
<iframe width="560" height="315" style="width: 70%" src="https://www.youtube.com/embed/ML8xsMY3EMI?si=uPx5DzlByxAA09xV" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
<iframe width="560" height="315" style="width: 70%" src="https://www.youtube.com/embed/bjASRdKKnOc?si=83Y8eTiPaxpXFiG-" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</center>

Overall, I got to do welding, machining, PCB soldering, coding, and control tuning in this project, which is really fitting as a Mechatronics final year project.
