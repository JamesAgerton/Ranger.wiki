# Celestial Clock
I think I need a central clock to base the celestial movement on. That way I can scroll a number to get back to daytime, or just let it ride. I could even have dates maybe?

# Sun
Easy peasy, use a strong Directional Light as the first atmospheric light (index 0). Be sure to add the Per Pixel Atmospheric Transmittance to let celestial objects be illuminated. Such as the moon.

## Eclipses
Moon shadow is an issue, make sure the lights are set as moveable objects. Should there be eclipses? Should the eclipses be a programmed event or a natural result of celestial movement? Maybe both? I could probably program it to do eclipses on demand.

# Moon
Less easy peasy. I want the moon to orbit, and also effect the lighting of the world. 

# Rings
Gonna put some rings up in the sky

# Stars
Post process didn't work very well. Instead, I'll try making a particle system to place stars in the sky past the orbit of the moon.

# Ambient Lighting
Night vision is an issue, i want it to be dark without the exposure rapidly changing. It looks like my character is passing out when he looks away from the moonlight. Looks like at night the max exposure should be -5, but during the day it should be 20 (EV100). It almost looks like the camera thinks its staring at the sun when it faces the sun, even though it's night.