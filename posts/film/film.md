---
title: The art and science of film photography
date: 2026-12-03
template: post.html
summary: Learning a bit about optics and photography
visible: "true"
---
<div style="display: flex; flex-direction: row; align-items: center; justify-content: center; gap: 20px;">
<img src="image_1796279370229.png" width="auto">
</div>

---

Hello all,

I've recently picked up an interest in film photography and have been playing around with this film camera that I bought!

I've always been pretty interested in photography, but I certainly wouldn't call myself a photographer by any means as I just amateurishly snap photos with my phone when convenient. Nonetheless, i've been trying to learn a thing or two about the art and science of taking images and film seemed like a wonderful introduction to the basics of the subject.

In any case, this turned out to be a wonderful adventure in learning about optics and lenses!

The camera I purchased was a Ricoh KR-30SP which came with a 50mm focal length lens (also manufactured by Ricoh). I bought it off Ebay for about $40 which seemed to be a pretty good deal. Not knowing much about what camera I should buy, I just picked one that looked pretty cool and seemed like it would be the right size for me.

Unfortunately when the camera arrived, I could not get it to properly take pictures. It seemed like the shutter worked fine but the mirror could not properly move. It turned out to be an easy fix, as it turned out that the adhesive holding the mirror down softened in the heat and caused it to slip out of position and clash with the camera body. I used a hair dryer and a plastic stick to warm the adhesive back up and push the mirror back into position before letting it cool down.

The first thing I noticed about the lens was the lettering on the front. First of all it clearly says "Ricoh", which is obviously the manufacturer. However, there are other features like "1:2" and "P" and "50mm" which I wasn't so sure about.
<div style="display: flex; flex-direction: row; align-items: center; justify-content: center; gap: 20px; transform: rotate(90deg);">
<img src="image_1796278560718.png" width="50%">
</div>
Furthermore, this lens is called a "prime lens", meaning that the focal length is fixed. Varifocal lenses, better known as zoom lenses, have adjustable focal lengths.

# Focal Length and Distance

After a bit of research, I learned that the "50mm" markings designate the focal length of the lens. While the focal *distance* of this lens is adjustable, the focal length is fixed at 50mm. 

What this means is that if we set the lens focus to infinity (by turning the dial until the red marking points at $\infty$), the image plane will be exactly 50mm from the optical center of the lens.

<div style="display: flex; flex-direction: row; align-items: center; justify-content: center; gap: 20px">
<img src="image_1796274530617.png" width="100%">
</div>

This diagram here nicely shows what I mean.

This also means that if we have an object that is not at infinity, say a subject close to the lens, then they will be awfully out of focus and blurry on the image plane. Hence, the infinity focus is only really suited for photographing far away subjects such as landscapes or buildings.

Now what does adjusting the dial do? Well if we want to photograph a subject that is not at infinity, then we need to adjust the focal distance of the lens so that the image plane is lined up with the film to ensure a crisp image.

<div style="display: flex; flex-direction: row; align-items: center; justify-content: center; gap: 20px">
<img src="image_1796274729206.png" width="auto">
</div>


As you can see, a closer object will be focused to an image plane that is further back than the focal point. This explains why turning the lens focus away from infinity causes the front of the lens to extend (ie move away from the film). It moves the optical center further back so that the image distance lines up with the camera film!

In general, the relationship between object distance and image distance is given by the thin lens equation.
$$
\frac{1}{f} = \frac{1}{d_o}+\frac{1}{d_i}
$$
Where $f$ is the focal length of the lens, $d_o$ is the distance to the object, and $d_i$ is the distance to the image plane.

The lens barrel actually has a set of markings on it. These indicate the optimal distance from the film to the subject for each focus mode! The green markings are in feet and the white markings are in meters.
<div style="display: flex; flex-direction: row; align-items: center; justify-content: center; gap: 20px; transform: rotate(-90deg)">
<img src="image_1796278622858.png" width="50%">
</div>

One interesting thing to mention here is that actual camera lenses are not single monolithic pieces of glass. The formulas we have been using so far are ideal models of an infinitely thin piece of glass that magically focuses light. However, in reality we use thick pieces of engineered glass which carry with them their own nonidealities. 

# Abberations and compound lenses
One example of such a nonideality is the concept of abberations. Real lenses do not focus light perfectly at every wavelength, meaning that longer wavelengths (redder colors) tend to have a longer focal length than shorter wavelengths (bluer colors). As a result, if you use a single lens to take an image, you may notice that the colors seem to separate near the borders of an object! This is known as chromatic abberation and occurs because while the lens may be perfectly focusing blue light, the red light coming from the object is out of focus just slightly causing it to halo around edges. One way to quantify the degree of chromatic abberations a piece of glass may have is called the "Abbe Number". Generally lower abbe number glasses suffer from more severe chromatic abberations.
<div style="display: flex; flex-direction: row; align-items: center; justify-content: center; gap: 20px">
<img src="image_1796277120959.png" width="auto">
</div>

There are other abberations too. Spherical aberrations are imperfections in the focus of a lens resulting from the lens being ground into a spherical profile to meet a certain radius of curvature. This is done because making good spherical surfaces of precise curvature is pretty easy these days, so it keeps the cost of a lens down. However the downside is that because spheres are not perfect lenses, the focal point is more like a focal "region". The result of this is that the sharpness of a lens is impaired.
<div style="display: flex; flex-direction: row; align-items: center; justify-content: center; gap: 20px">
<img src="image_1796277171346.png" width="50%">
</div>

The top lens is perfect with no spherical abberations, and you can see that the focal point is indeed a point. The bottom lens has spherical abberations and the focal point is smeared out.
One way to prevent spherical abberations is to create aspheric optics. However, it generally costs a lot more to produce these as their production methods are more complicated.

Other lens defects include field curvature and vignetting. 

In any case, these defects are unavoidable and are just inherent to the glass material or lens geometry. However, it turns out that by *combining* many different lenses together, we can somewhat cancel out a lot of these defects! This is why modern camera lenses are enormously complicated optical assemblies with many different stacked lenses and other optical elements.

A simple example of this in action is the Achromatic Doublet!
<div style="display: flex; flex-direction: row; align-items: center; justify-content: center; gap: 20px">
<img src="image_1796277751157.png" width="auto">
</div>
By stacking a low dispersion crown glass with a high dispersion index flint glass, we can correct chromatic abberations pretty well!

Here's an interesting cross section of what a modern camera lens might look like:
<div style="display: flex; flex-direction: row; align-items: center; justify-content: center; gap: 20px">
<img src="image_1796277835554.png" width="auto">
</div>

Lots of glass!

All of these different optical elements are carefully arranged to eliminate as many of these unwanted abberations and distortions from the final image.
# Aperture

Now, there's more to a lens than just focus! You'll notice that many lenses, mine included, have an iris looking aperture on the front. This is called unsurprisingly the "aperture" of the lens, and serves to control how much light enters the camera. This is important, as the amount of light hitting the film determines the level of exposure in the image. Overexposing will leave a white mess, while underexposing leaves the film dark and featureless. Hence, it is important to get this right!
<div style="display: flex; flex-direction: row; align-items: center; justify-content: center; gap: 20px">
<img src="image_1796275680192.png" width="auto">
</div>

I have attached a few examples of what various aperture settings look like. 

# F-number
Together, the aperture and the focal length form the "f-number". Specifically, the f-number is the ratio of the focal length to the aperture diameter:
$$
F =\frac{f}{d}
$$

Why is f-number important? well consider that focal length is sort of a measure of how "small" your field of view is. Lets suppose we look at the sky which has a uniform brightness. We then control the aperture to be fixed at say 25mm. As we make the focal length longer, the camera effectively allows a smaller and smaller cone of light to enter, meaning that the image gets dimmer as focal length increases. Another way to think of this is that we're shrinking the field of view so we see less and less sky, so we end up getting less light landing on the film.

However, consider what would happen if we kept focal length constant while expanding the aperture. In this case, as the aperture grows larger, we end up accepting more and more light because the opening is physically larger.

As you can see, if you want to control the amount of light entering the camera, we need to consider both focal length AND aperture. If we increase the focal length, we need to increase the aperture to keep the light intensity the same. Hence, what actually matters is the ratio of focal length to aperture. This is the F-number, and it is a quick way to compare exposure across different lens models and types. You can have a lens with a huge aperture and long focal length and I can set my lens to have the same exposure even if my aperture and focal length are different. It only matters that the ratio is the same.

So we indicate f number with the following format: $\text{f/}F$.

For example, if we have a 50mm lens, with a 25mm wide opening, then the f-number is 2. Hence, we denote this as an $\text{f/}2$ lens.

Now, if we look at the front of the lens, we see a marking that reads "1:2". This tells us that the lens has a minimum f-number of $\text{f/}2$. Since we know that the focal length is 50mm, the largest aperture must therefore be 25mm which indeed checks out with my measurements.

There are a series of standard f-numbers, which we call stops. Essentially, the exposure scales as $1/F^2$, so we have f-stops $2, 2.8, 4, 5.6, ...$. Each stop we move up halves the light entering. For example, F-2.8 lets in half the light that F-2 lets in.
# Automatic F-number setting

Now, when we go around the world and take nice pictures with this camera, we're going to be in all different kinds of lighting conditions. It'd be a real hassle to have to mentally calculate what f-number to set our lens to in every situation, as a small miscalculation could ruin our image! In any case, its just a lot of effort so wouldn't it be nice to have the camera automatically measure the light intensity and set the f-number for us?

Well, this is exactly what the camera does! On the lens barrel we see another series of numbers and letters. These are f-number settings, so you can turn the dial to pick a specific f-number for the lens to be at when you take a picture. For example, setting it to 16 will set the lens to $\text{f/}16$, ie have an aperture of 3.125mm.  However, if we set it to the P mode, the camera will use its built-in light sensor to calculate the optimal exposure, and set the f-number for us! This was a huge help for me as I certainly do not have the experience to be fiddling with f-numbers on my first go with film photography. Perhaps some time in the future I will be able to be independent from the automatic f-number setting.

# Why is it called an SLR?
These cameras are called SLRs, standing for "Single Lens Reflex". This is because they have a single lens which is used for projecting the image onto both the film and the viewfinder so that you can see the image before taking. The way this works is that a mirror inside the camera bounces the lens image up and into the viewfinder when you are preparing to take the image. Once you press the shutter button, the mirror flips up and out of the way, so that the image can travel unobstructed through the camera body and be focused onto the film.

<div style="display: flex; flex-direction: row; align-items: center; justify-content: center; gap: 20px">
<img src="image_1796276754323.png" width="auto">
</div>

# Exposure time
When you click the button to take a picture, the camera briefly and precisely lifts a shutter, taking the 35mm film out of the darkness for a split second. During this process, the mirror inside the camera flips up and out of the way, allowing the image formed by the lens to be focused onto the sensitive film in the back of the camera. Then, before you know it, the shutter closes and the film is once again back in darkness. 

We obviously don't want the film to just be hanging out in whatever light comes through the camera when we're not ready, so we keep it in complete darkness until we hit that shutter button. I've already discussed how the F-number controls how much light enters the camera, but what *really* matters is how much light hits the film. For this, we control the shutter speed. 

Even if we have an extremely large F-number, meaning we have a tiny aperture and super long focal length which lets in barely any light, if we leave the film out for hours it will still get overexposed because the incident light gradually exposes the film! Hence, exposure depends on both the exposure time/shutter speed, and the F-number.

<div style="display: flex; flex-direction: row; align-items: center; justify-content: center; gap: 10px; transform: rotate(-90deg);">
<img src="image_1796278389091.png" width="50%">
</div>
We designate the shutter speed in terms of a fraction of a second. On the top of the camera, it says "P, B, 4s, 2s, 1, 2, 4, 8" and so on. P is an automatic shutter speed setting where the camera automatically calculates the right shutter speed for you. B is bulb mode, meaning you can control the shutter time by controlling when you release the shutter button.

4s and 2s both tell you that the camera will leave the shutter open for 4 or 2 seconds respectively.

Now, 1, 2, 4, 8 and so forth are fractions of a second. 1 is just 1 second, but 2 stands for 1/2 of a second while 4 is 1/4th of a second. It goes all the way down to 1/2000th of a second!

I just leave my camera in the P mode so that it sets the exposure time for me automatically.

# Finally, the photos

Now after learning a good bit of optics, we can appreciate some of the photos that I took with the camera!

I sent these to Hunt's Photography shop here in boston, and I think that they did a wonderful job processing the film and scanning it for me. These photos are taken from a few spots I frequent on the MIT campus, as well as a few images along Newbury street and at BU.

<img src="image_1796278777426.jpg" width="auto">

<img src="image_1796278798831.jpg" width="auto">

<img src="image_1796278808883.jpg" width="auto">

<img src="image_1796278831816.jpg" width="auto">

<img src="image_1796278838745.jpg" width="auto">

<img src="image_1796278941092.jpg" width="auto">

<img src="image_1796278848606.jpg" width="auto">

<img src="image_1796278879545.png" width="auto">

<img src="image_1796278981120.png" width="auto">

# Future
Theres still so much to learn regarding film photography! I haven't even gotten into the chemistry of the film, or the various niche aspects of optical design that go into designing high quality camera lenses! I think I'll update this post in the future with more information about these things when I have more time.