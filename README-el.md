# Ελληνικό πακέτο γλώσσας για το [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/greek?color=success&label=stable)](https://packagist.org/packages/flarum-lang/greek)
[![License](https://img.shields.io/packagist/l/flarum-lang/greek)](https://packagist.org/packages/flarum-lang/greek)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/greek)](https://packagist.org/packages/flarum-lang/greek/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/greek)](https://packagist.org/packages/flarum-lang/greek/stats)

Ελληνικές μεταφράσεις για το Flarum και δημοφιλείς επεκτάσεις ([πλήρης λίστα](#κατάσταση-μεταφράσεων)). Απαιτείται Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> ή νεότερο.

[Read in English](https://github.com/flarum-lang/greek/blob/2.x/README.md)

<!-- flarum-lines-start -->

Βλέπετε το πακέτο γλώσσας για το **Flarum 2.x**. Μπορείτε να δείτε ποια έκδοση χρησιμοποιεί το φόρουμ σας στην αρχική σελίδα του πίνακα διαχείρισης.

Το φόρουμ σας χρησιμοποιεί Flarum 1.x; [Μετάβαση στο πακέτο γλώσσας για το Flarum 1.x](https://github.com/flarum-lang/greek/tree/master).

<!-- flarum-lines-stop -->


## Μετάφραση

**[Μεταφράστε στα ελληνικά στο Weblate](https://weblate.rob006.net/languages/el/flarum2/)**

Οι μεταφράσεις γίνονται στο Weblate, δεν χρειάζονται γνώσεις προγραμματισμού ή Git. Μπορείτε επίσης να ανοίξετε ένα pull request στο [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) (κλάδος `flarum2`, κατάλογος `translations/el/`). Μην επεξεργάζεστε τα αρχεία μετάφρασης σε αυτό το αποθετήριο: δημιουργούνται αυτόματα και οι αλλαγές σας θα αντικατασταθούν.


## Συντηρητές

<!-- maintainers-start -->

Αυτό το πακέτο γλώσσας συντηρείται από: [@futuresound](https://github.com/futuresound). Οι νέες εκδόσεις δημοσιεύονται αφού τις εγκρίνει ένας συντηρητής, ή αυτόματα μετά από περίπου μία εβδομάδα αν δεν απαντήσει κανείς.

<!-- maintainers-stop -->


## Εγκατάσταση

Με το [Composer](https://getcomposer.org/), στον κατάλογο του φόρουμ σας:

<!-- install-command-start -->

```console
composer require "flarum-lang/greek:*"
```

<!-- install-command-stop -->

Με το [Extension Manager](https://github.com/flarum/extension-manager): βρείτε το `flarum-lang/greek` στον πίνακα διαχείρισης και εγκαταστήστε το.

Στη συνέχεια, ενεργοποιήστε το πακέτο γλώσσας στον πίνακα διαχείρισης. Μπορείτε να το ορίσετε ως προεπιλεγμένη γλώσσα στη σελίδα *Βασικές ρυθμίσεις* (*Basics*).


## Ενημέρωση

```console
composer update flarum-lang/greek
php flarum cache:clear
```

Το Extension Manager διαγράφει την cache από μόνο του.


## Ασταθής έκδοση

Η ασταθής έκδοση περιέχει τις πιο πρόσφατες μεταφράσεις, πριν ελεγχθούν και κυκλοφορήσουν. Εγκαταστήστε την με το Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/greek:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

Για να επιστρέψετε στις σταθερές εκδόσεις, εκτελέστε την εντολή από την ενότητα [Εγκατάσταση](#εγκατάσταση) και διαγράψτε την cache.


## Προβλήματα και προτάσεις

Αναφέρετέ τα στο [GitHub](https://github.com/flarum-lang/greek/issues) ή στο [φόρουμ](https://discuss.flarum.org/d/26162).


## Κατάσταση μεταφράσεων

### Πυρήνας του Flarum

| Στοιχείο | Κατάσταση |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/el/) |
| Validation | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/el/) |

### Επίσημες επεκτάσεις

<!-- flarum-extensions-list-start -->

| Επέκταση | Κατάσταση |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/el/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/el/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/el/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/el/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/el/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/el/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/el/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/el/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/el/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/el/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/el/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/el/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/el/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/el/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/el/) |

<!-- flarum-extensions-list-stop -->

### Επεκτάσεις των Friends of Flarum

<!-- fof-extensions-list-start -->

| Επέκταση | Κατάσταση |
| --- | --- |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-best-answer/el/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-drafts/el/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-statistics-widget/el/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/el/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-oauth/el/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-polls/el/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-share-social/el/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-terms/el/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/el/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/el/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-directory/el/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-username-request/el/) |

<!-- fof-extensions-list-stop -->

### Επεκτάσεις της κοινότητας

<!-- various-extensions-list-start -->

| Επέκταση | Κατάσταση |
| --- | --- |
| [`clarkwinkelmann/flarum-ext-likes-received`](https://github.com/clarkwinkelmann/flarum-ext-likes-received) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/clarkwinkelmann-likes-received/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-likes-received/el/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-discussion-views/el/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Κατάσταση μετάφρασης](https://weblate.rob006.net/widgets/flarum2/el/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-profile-cover/el/) |

<!-- various-extensions-list-stop -->

### Επεκτάσεις premium

<!-- premium-extensions-list-start -->

| Επέκταση | Κατάσταση |
| --- | --- |

<!-- premium-extensions-list-stop -->


## Ευχαριστίες

Αυτό το πακέτο γλώσσας είναι μέρος της [συλλογικής προσπάθειας μετάφρασης του Flarum](https://github.com/rob006-software/flarum-translations).

Οι μεταφράσεις των ημερομηνιών προέρχονται από το [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/el.js).
