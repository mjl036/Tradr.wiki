The apps Nav Bar at the bottom of the screen was created using the Tabs from expo-router and expo-router/stack. It requires the use of a subfolder in the project to hold all the different screens we want to appear on the bar. In order to make it work as well as style it, two different _layout.tsx files are created one inside the subfolder and one outside. The outside subfolder handles creating the stack based on the contents of the sub folder:
## Stack _layout.tsx
* `import { Stack } from 'expo-router/stack';`
* `export default function Layout() {`
* `return (
        <Stack>
            <Stack.Screen name="(tabs)" options={{ headerShown: false, headerBackTitleVisible: false }} />
        </Stack>
    );
}` Creates a stack Navigator that will utilize the files in the "tabs" file 
## Tabs _layout.tsx
* `import FontAwesome from '@expo/vector-icons/FontAwesome';
import { Tabs } from 'expo-router';`
* `export default function TabLayout() {`
* `return (`
* `<Tabs screenOptions={{ tabBarActiveTintColor: 'blue', tabBarActiveBackgroundColor: 'lightblue', tabBarInactiveBackgroundColor: 'grey', tabBarInactiveTintColor: 'white' }}>` This creates a Tab at the bottom of the screen using the styling that was provided
* `<Tabs.Screen name="settings" options={{
                headerShown: false, title: 'Settings', tabBarIcon: ({ color }) => <FontAwesome size={28} name='cog' color={color} />,
            }}
            />` This is one example of how different pages are put onto the tab bar for navigation. Tab.Screen name="" routes to the desired file. Title changes the name that the tab displays on the bar
