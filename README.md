MCALCULATOR (Console Edition) 🐺
===============================
Bilimsel hesap makinesi: trigonometrik, hiperbolik, log/exp, pow, sqrt.

Derleme (Windows - MinGW):
1) MinGW (g++) kurulu olsun ve PATH'e ekli olsun.
2) Komut satırında bu klasöre gelin ve çalıştırın:
   g++ -std=c++17 -O2 -static -s MCALCULATOR.cpp -o MCALCULATOR.exe
3) Çalıştırın: MCALCULATOR.exe

Derleme (Linux/macOS):
   g++ -std=c++17 -O2 MCALCULATOR.cpp -o MCALCULATOR
   ./MCALCULATOR

Sahip adı (banner'da görünen): 
- MCALCULATOR.cpp dosyasında: static const char* OWNER_NAME = "YOUR NAME";
  kısmını kendi adınızla değiştirin.

Kurulum Paketi (Inno Setup - Windows):
1) Inno Setup'ı kurun.
2) Aynı klasörde aşağıdaki dosyalar olsun:
   - MCALCULATOR.exe
   - bozkurt.ico
   - MCALCULATOR.iss
3) MCALCULATOR.iss dosyasını Inno Setup ile açın, Build > Compile.
4) MCALCULATOR-Setup.exe oluşturulur.

İpucu:
- Konsol uygulaması ikon göstermez; ikon kurulum paketindeki kısayollara uygulanır.
- Qt gerekmez; saf C++ ile çalışır.
