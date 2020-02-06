Welcome to the TechAnimation blog! This is a collection of reflections on each lecture of CMU 15-464 Technical Animation.

1.15
Today was a brief intro into 4 different aspects of technical animation, and the discovery that struck me was how much they all overlap: most animations nowadays use motion capture to collect data and summarize into patterns, from which they use keyframing to generate procedures and simulations. I was also pretty impressed by Avatar's use of motion capture on all parts of the human body, and the difficulty in using procedures on random paths.

1.22
Today we visited the Motion Capture Lab, and Justin, the staff there, demonstrated how the markers and cameras interact. I was amazed by the precision of the markers captured by cameras that seem pretty far away, and the real-time processing and display of the data. What struck me was the ease of this whole process: tight clothes, some reusable markers, cameras, and you're done!

1.27
Today we talked about using Jacobians to approximate smooth motion given source, target, and degrees of freedom. We have to use many degrees of approximations, like approximating curves as lines by assuming small angles, and approximating solutions to linear systems by pseudo-inverses and even transposes of the Jacobians. But because we are working at a really short time scale, the accumulated effects seem pretty realistic.

1.29
Today we were introduced to our first mini-project and learned about some alternative IK techniques like Cyclic-Coordinate Descent and FABRIK. I’m particularly impressed by FABRIK’s concise approach and the smooth results it achieved compared to CCD and Jacobian approaches, and I look forward to reading about how it resolves cases with constraints.

2.3
Today we mainly covered representations of 3D rotations: Euler angles and quaternions, as well as some implementations of motion editing, like pre-computing paths to the goal, and fitting known gestures by b-splines. These interpolations seem not too hard, but it's still impressive that the algorithm can run so fast, even accommodating to dynamic changes in obstacle locations.