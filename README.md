PogodnaPogoda to prosta aplikacja desktopowa stworzona w języku C# z wykorzystaniem technologii Windows Forms. Program pobiera aktualne dane meteorologiczne dla Gdańska za pośrednictwem publicznego API Open-Meteo i prezentuje je w interfejsie graficznym.

 Funkcjonalności

Aplikacja umożliwia sprawdzenie następujących informacji:

 Temperatura – aktualna temperatura powietrza.

 Wilgotność – względna wilgotność powietrza.

 Warunki pogodowe – opis aktualnych warunków na podstawie kodu pogodowego WMO.

 Prędkość wiatru – aktualna prędkość wiatru.

Kierunek wiatru – określenie kierunku wiatru (północ, południe, wschód, zachód).

Technologie

Projekt został wykonany z wykorzystaniem następujących technologii:

C# – główny język programowania.

.NET 8 – platforma uruchomieniowa.

Windows Forms – interfejs graficzny aplikacji.

Newtonsoft.Json – biblioteka służąca do przetwarzania i deserializacji danych JSON.

Open-Meteo API – zewnętrzne źródło danych pogodowych.

Źródło danych

Aplikacja korzysta z publicznego API Open-Meteo:

https://open-meteo.com/

Dane pobierane są dla następujących współrzędnych geograficznych:

Szerokość geograficzna: 54.3523

Długość geograficzna: 18.6491

Lokalizacja: Gdańsk, Polska.

Wykorzystywane parametry API:

temperature_2m

relative_humidity_2m

weather_code

wind_speed_10m

wind_direction_10m

 Wymagania

Do uruchomienia projektu wymagane są:

System operacyjny Windows.

.NET 8 SDK lub odpowiednie środowisko uruchomieniowe.

Połączenie z Internetem.

Dostęp do API Open-Meteo.
