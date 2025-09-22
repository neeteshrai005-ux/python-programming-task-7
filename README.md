# python-programming-task-7.  import requests
import json

def get_weather(api_key, city):
    base_url = f"http://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units=metric"
    response = requests.get(base_url)

    if response.status_code == 200:
        data = response.json()
        weather_info = {
            'city': city,
            'temperature': data['main']['temp'],
            'humidity': data['main']['humidity'],
            'conditions': data['weather'][0]['description']
        }
        return weather_info
    else:
        return None

def main():
    api_key = input("Enter your OpenWeatherMap API key: ")
    city = input("Enter city name: ")

    weather_data = get_weather(api_key, city)

    if weather_data:
        print(f"Weather in {weather_data['city']}:")
        print(f"Temperature: {weather_data['temperature']}°C")
        print(f"Humidity: {weather_data['humidity']}%")
        print(f"Conditions: {weather_data['conditions']}")
    else:
        print("City not found or API error.")

if __name__ == "__main__":
    main()
