file-format.png: file-format.fig Makefile
	fig2dev -L eps $< file-format.eps
	# Size is magical, gets us to 917 pixels, which is close to the 920 or so pixels wide the
	# github wiki uses.
	pstopnm -stdout -ysize 4430 file-format.eps | pnmflip -cw | pnmcrop -white | pnmscale 0.25 >file-format.ppm
	WIDTH=`head -2 file-format.ppm | tail -1 | awk '{print $$1}'` && echo "WIDTH=$$WIDTH" && [ $$WIDTH -ge 915 -a $$WIDTH -lt 920 ]
	pnmtopng -compression 9 file-format.ppm >$@-new
	rm file-format.ppm file-format.eps
	mv $@-new $@
