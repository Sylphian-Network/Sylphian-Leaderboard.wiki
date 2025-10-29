Leaderboards can be created in two ways. Either by adding directly to this add-on, or by creating a provider in another add-on.

## Creating a leaderboard using a separate add-on
This can be done in three easy steps.

### First create a provider
This provider creates a leaderboard of users ranked by total messages.  
It defines columns, builds a finder, and maps each row to displayable data.
```php
<?php

namespace Vendor\Addon\Leaderboard\Provider;

use Sylphian\Leaderboard\Provider\AbstractProvider;
use XF\App;
use XF\Entity\User;
use XF\Mvc\Entity\Entity;
use XF\Mvc\Entity\Finder as EntityFinder;

class MostMessagesProvider extends AbstractProvider
{
    public function getKey(): string
    {
        return 'most_messages';
    }

    public function getTitle(): string
    {
        return 'Most messages';
    }

    public function getDescription(): ?string
    {
        return 'Users ranked by total message count (posts).';
    }

    public function getColumns(): array
    {
        return [
            ['key' => 'position', 'label' => 'Position'],
            ['key' => 'username', 'label' => 'User'],
            ['key' => 'messages', 'label' => 'Messages'],
        ];
    }

    public function buildFinder(App $app): EntityFinder
    {
        return $app->finder('XF:User')
            ->where('user_state', 'valid')
            ->where('is_banned', 0)
            ->order('message_count', 'DESC');
    }

    /** @param User $entity */
    public function mapRow(Entity $entity, int $position): array
    {
        return [
            'position' => $position,
            'username' => $entity, // allow <xf:username>
            'messages' => (int) ($entity->get('message_count') ?? 0),
        ];
    }

    public function canView(App $app): bool
    {
        return true;
    }
}
```

What this does is:
This provider defines a leaderboard called **“Most messages”** that ranks users by their total post count.

Here’s how it works:
- **`getKey()`** - The unique identifier used internally for this leaderboard.
- **`getTitle()`** - The display name shown to users in the drop down selection.
- **`getDescription()`** - A short summary shown above the leaderboard.
- **`getColumns()`** - Defines which columns appear in the leaderboard table (Position, Username, Messages).
- **`buildFinder()`** - Builds a XenForo entity finder to fetch users, filtering out banned or invalid ones and ordering them by message count.
- **`mapRow()`** - Maps each user entity into a row of leaderboard data, returning their position, username (rendered with `<xf:username>`), and message count.
- **`canView()`** - Determines whether this leaderboard should be visible to the current visitor (always `true` in this example).

When the leaderboard system loads, it will call each of these methods to generate the final leaderboard table shown in XenForo.

### Next, Create a Listener Class
This class registers your custom provider with the Sylphian Leaderboard system when the leaderboard list is being built.

The class would look something like this:
```php
<?php

namespace Vendor\Addon\Listener;

use Vendor\Addon\Leaderboard\Provider\MostMessagesProvider;

class LeaderboardProviders
{
    public static function providers(array &$providers): void
    {
        $providers[] = new MostMessagesProvider();
    }
}
```
You can see we simply add in our provider into the providers array.

### Finally, we create the code event listener
This is done in the admin control panel.

The areas that are required are:
- Listen to event: `sylphian_leaderboard_providers`
- Execute callback: `Vendor\Addon\Listener\LeaderboardProviders`::`providers`
- Add-on: `Vendor/Addon`

Now load the leaderboards up, and you should see your new leaderboard added into the mix.

## Creating a leaderboard inside Sylphian/Leaderboard
> This needs to be added.