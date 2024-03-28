# Pages
Pages can be found in the `./src/pages` directory. For our use case, if you would like to add a page, navigate to `./src/App.jsx`, import the page and create a Route for it as in the other examples. 

To add the page to the navigation bar, go to `./src/components/NavMenu.jsx`. Here, you will notice some lines, currently:
```html
                    <div className='flex space-x-4'>
                        <div>
                            <Link to='/' className='flex items-center py-5 px-2 text-gray-200 hover:text-gray-400 no-underline'>FitAssist</Link>
                        </div>
                        <div className='hidden md:flex items-center space-x-1'>
                            <Link to='/about' className='p6-5 px-3 hover:text-gray-400'>About</Link>
                        </div>
                        <div className='hidden md:flex items-center space-x-1'>
                            <Link to='/profile' className='p6-5 px-3 hover:text-gray-400'>Profile</Link>
                        </div>
                    </div>
```

To add your page to the navigation menu, you should copy the styling and add a new `Link`, with the link location being whatever you set it to be in the corresponding Route in `./src/App.jsx`. For example, if you have a Route pointing to '/info', it can be added to the navigation menu as follows (see the bottom):
```html
                    <div className='flex space-x-4'>
                        <div>
                            <Link to='/' className='flex items-center py-5 px-2 text-gray-200 hover:text-gray-400 no-underline'>FitAssist</Link>
                        </div>
                        <div className='hidden md:flex items-center space-x-1'>
                            <Link to='/about' className='p6-5 px-3 hover:text-gray-400'>About</Link>
                        </div>
                        <div className='hidden md:flex items-center space-x-1'>
                            <Link to='/profile' className='p6-5 px-3 hover:text-gray-400'>Profile</Link>
                        </div>
                        <div className='hidden md:flex items-center space-x-1'>
                            <Link to='/info' className='p6-5 px-3 hover:text-gray-400'>Info</Link>
                        </div>
                    </div>

```

# Recoil: application global state
Recoil can be used to store state for the whole application, shared between components or pages. This global stage may be stored in a so-called *atom*. The atoms used in this project are stored in `./src/shared_state/Atoms.jsx`. Here are the contents of `Atoms.jsx` currently:
```js
import { atom } from 'recoil';

export const userState = atom({
    key: 'user',
    default: '',
})
```
This global state, once set, can then be accessed within components throughout the application. For example, it is used in the navigation menu:
```js
import { userState as userAtom } from '../shared_state/Atoms';
import { useRecoilState } from 'recoil';

const NavMenu = () => {
    const [userState, _setUserState] = useRecoilState(userAtom);
};

```
# User authentication
User authentication is implemented through interaction between the frontend application and Google Firebase. In order for this to work, you must download a `.env.local` file and place it in the root directory of this repository.

Authentication is fully implemented now; the application is wrapped by an AuthProvider component.

## Authorised requests
A hook was created to create authorised GET requests. You can use useAuthenticatedRequest in other parts of the application to create GET requests with user authentication using Firebase.