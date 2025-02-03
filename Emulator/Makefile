all:
	mkdir -p obj
	g++ -o obj/emulator emulator.cpp translate.cpp -g -std=c++11

clean:
	rm -rf obj/emulator
	rm test_output/data.hex
	rm test_output/inst.hex
	rm test_output/inst.asm
