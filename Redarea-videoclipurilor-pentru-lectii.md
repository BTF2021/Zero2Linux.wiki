>[!IMPORTANT]
> Incepand cu 1.2, nu se mai pot reda videoclipuri. Aceasta pagina nu se mai aplica pentru versiunile noi

## Probleme cu VideoStreamPlayer
Godot are o metoda de a reda videoclipurile, prin intermediul nodului VideoStreamPlayer, dar exista probleme legate de implementarea curenta:

* **Setarea videoclipului la un anumit punct nu este posibila**
* Numai formatul Ogg Theora (a nu se confunda cu Ogg Vorbis) poate fi redat
* Viteza de redare nu poate fi setata si nu tine cont de [Engine.time_scale](https://docs.godotengine.org/en/stable/classes/class_engine.html#class-engine-property-time-scale)
* Videourile nu pot fi redate prin intermediul unui URL

Redarea videoclipurilor in lectii nu era posibila prin implementarea curenta, deoarece nu se putea seta videoclipul la un anumit punct.
Din fericire, exista posibilitatea de a rezolva aceste probleme, prin intermediul unui addon (GDExtension).

## EIRTeam.FFmpeg
[EIRTeam.FFmpeg](https://github.com/EIRTeam/EIRTeam.FFmpeg) este un addon pentru decodarea videoclipurilor, folosind [FFmpeg](https://ffmpeg.org/). Prin intermediul acestui addon, se poate reda formatul video dorit (daca exista decodor in FFmpeg), dar si rezolva prima problema a VideoStreamPlayer. 
Pentru utilizator, este necesar doar sa existe fisierele FFmpeg impreuna cu executabilul.

## Cum este folosit EIRTeam.FFmpeg in Zero2Linux
Zero2Linux foloseste versiunea addonului [1.0.4](https://github.com/EIRTeam/EIRTeam.FFmpeg/releases/tag/autobuild-2023-12-04-05-43) si versiunea 6.0 pentru FFmpeg. Libraria contine doar librariile libvpx (pentru vp8) si libvorbis (pentru vorbis). Buildul a fost generat prin intermediul [acestor scripturi](https://github.com/BTF2021/FFmpeg-Builds). Mai multe informatii se pot gasi in [documentatie](https://eirteam-docs.readthedocs.io/en/latest/documentation/ffmpeg/ffmpeg_getting_started.html#the-ffmpeg-library).

Fisierele FFmpeg se gasesc in fisierele zip cu numele Full. Momentan, Android nu are suport pentru redarea videoclipurilor din lectii. Daca sunt prezente, optiunea de a reda videoclipuri in lectii (acolo unde este cazul) va fi prezenta, se poate regla volumul videoclipurilor in setari si este mentionata utilizarea librariilor FFmpeg in sectiunea "Despre".
