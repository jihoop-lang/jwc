# JWC wallpaper artwork

[Korean](artwork.ko.md)

[Orbit](../assets/orbit.png), [Flare](../assets/flare.png), [Aurora](../assets/aurora.png) and [Dusk](../assets/dusk.png) are the four built-in wallpapers. They share a deterministic star field and a 2560 × 1600 canvas. The [Jihoop renderer](../art/orbit.jhp) draws a ringed planet, a glowing disc, northern lights over a lake and the setting sun. It runs offline without a GPU. To rebuild the files with Jihoop and ImageMagick, run

```sh
jihoop build --offline -O3 art/orbit.jhp -o out/orbit
mkdir -p assets/compact
for name in orbit flare aurora dusk; do
    ./out/orbit "$name" | magick ppm:- -strip -define png:compression-level=6 -define png:compression-filter=5 "assets/$name.png"
    ./out/orbit "$name" --compact | magick ppm:- -strip -define png:compression-level=6 -define png:compression-filter=5 "assets/compact/$name.png"
done
```

Use `convert` for ImageMagick 6.

Outputs up to 1280 × 800 physical pixels start with a smaller set. Each pixel averages four samples of the original artwork. Expanding the desktop loads the full-size textures in the background. The shell applies EXIF orientation when loading a personal photo.

The shell keeps earlier images available under **Settings → Choose image…** in the wallpapers directory.

## Previous collection

The four earlier prints are rendered from Jihoop source at 2560 × 1600. [Ridge](../art/ridge.jhp) uses cut shadows and snow fields. [Beacon](../art/beacon.jhp) varies the spacing of the waves with depth. [Mesa](../art/mesa.jhp) builds sandstone strata and dunes. [Signal](../art/signal.jhp) draws a radio telescope and a crescent moon. They share [paper grain, edge texture and RGB output](../art/ink.jhp).

The shell uses centered cover, keeping proportions and cropping overhanging edges. Use Settings to change the current workspace. Run `./out/jwc --wallpaper FILE` for a custom image. The screenshots and [tour](jwc.mp4) show actual compositor frames.

## Rebuild a print

The PNG files are ready to use. To redraw them, install ImageMagick and run these commands from the checkout. For Mesa or Signal, replace `beacon` in the last two lines with `mesa` or `signal`.

```sh
jihoop build --offline -O3 art/ridge.jhp -o out/ridge
./out/ridge | magick ppm:- -strip assets/ridge.png
jihoop build --offline -O3 art/beacon.jhp -o out/beacon
./out/beacon | magick ppm:- -strip +dither -colors 240 -define png:compression-level=9 PNG8:assets/beacon.png
```

## Earlier wallpapers

The previous four wallpapers are preserved as their original ImageGen outputs in `assets/`. For example, launch `./out/jwc --wallpaper assets/afterglow.png` to use Afterglow.

## Generation prompts

### [Afterglow](../assets/afterglow.png)

Use case: illustration-story. Asset type: the default full bleed desktop wallpaper of a premium Linux window compositor. Generate ONLY a beautiful refined, highly art-directed original landscape illustration, very wide horizontal 16:9. A dreamy late summer evening above a still alpine lake. A bright butter-yellow round setting sun centered at about 64% across the image, 44% down, glowing behind a few fine horizontal coral-orange cloud ribbons. Mellow peach, bright tangerine, warm apricot near the horizon, and a rich periwinkle to deep ultramarine gradient at the very top with a handful of tiny star dots. Small birds flying across the open sky. Dramatic elegant layers of broad flowing mountain silhouettes receding into warm mist, dusty orchid to blue-violet ridges and very dark inky indigo at the near edges. A broad open quiet lake with small horizontal ripples and the gold sun glancing on the still water, receding towards the center. A tiny dark pine-covered island just right of center and fine silhouetted conifers on rocky outcrops in both lower corners. Dreamy atmospheric depth. Graphic screen print shapes, sharp cut silhouettes, subtle fine dithered paper grain, delicate painterly wisps and reflected light. Iconic, tasteful contemporary travel-poster art, uncluttered, polished. Make it large-scale, luminous, tranquil and magical; no busy detail behind desktop icons. No UI, no graphics or icons, no frame, no border, no watermark, no words or letters, no typography, no buildings, no people.

### [High tide](../assets/tide.png)

Use case: illustration-story. Asset type: premium desktop wallpaper illustration for Linux. A wide 16:9 landscape of a tranquil Korean coastal town on a headland on a sunny breezy day, viewed from a high grassy cliff path with fluttering white daisies in the lower left corner, the dramatic blue-green ocean wrapping around dark rocks below. A small white lighthouse with a vermilion cap stands on the promontory slightly left of center surrounded by a tiny cluster of colorful red terracotta roofs and cypress trees. Distant scattered misty islands to the right and a tiny white sailboat on glittering water. A large fluffy white cumulus cloud high on the far right with the rest of the bright blue sky as clean negative space. Rich Mediterranean cobalt, jade-green hills, bright turquoise water, warm amber accents. Distinct contemporary retro travel poster aesthetic, elegant graphic screen print forms, rich gradients, painterly highlights, delicate textures and supporting details, paper grain. Surreal clarity and atmosphere of a beautiful summer memory. Intentional composition, vivid, luminous, airy. No frame, no lettering, no people, no logos, no text, no watermark, no UI, no typography.

### [Meadow](../assets/meadow.png)

Use case: illustration-story. Asset type: a premium desktop wallpaper illustration. Very wide 16:9 panorama, a windswept valley of lush jade green rolling hills with soft sunny yellow-green patches and long violet shadows in late afternoon, against a hazy line of fantastical blue mountains beyond the softly lit valley. A lonely rounded tree with a broad canopy on the curved green ridge in the lower-right third. A tiny winding cream path descends from near the tree through an immense open meadow dotted with a few small coral and cream wildflowers, receding towards the left. Clear airy azure spring sky with beautiful big fluffy pink and creamy white cumulus clouds high along the left, tiny puffs and a contrail distant in the open sky. Fresh, peaceful and luminous, moving sense of wide open grassland and sky. Sophisticated stylized contemporary travel-poster illustration, graphic screen-print compositions, handpainted atmospheric depth with elegant gradients and subtle fine dithered texture. Uncluttered and art directed, not a photo. No people, no buildings, no lettering, no logos, no border, no words or text, no UI.

### [Polar night](../assets/polar.png)

Use case: illustration-story. Asset type: a premium desktop wallpaper. Very wide 16:9 panoramic artwork, quiet Nordic night. A small secluded A frame cabin in dark pine woods by a sweeping frozen river in a valley, with one tiny warm amber light glowing from its window. Vast indigo starry midnight sky with the enchanted sweep of delicate aurora borealis in graceful broad ribbons of jade, mint and turquoise light, gently curving in an S shape from upper left to the middle of the horizon. A tiny shooting star. Steep craggy mountains with blue white snow, crisp silhouetted dark conifers heavy with snow in corners, tiny dash of warm cabin light reflected in the stream. Deep subdued navy, petrol and icy blue under the luminous lights. Exquisite original illustrated nature print, sophisticated stylized graphic screen print design, gradients and fine paper grain, sharp shapes balanced with painterly details. Deliberately composed and uncluttered even at small size, matte finish. No text, no borders or frame, no UI, no logo, no watermark, no people, no lettering.
