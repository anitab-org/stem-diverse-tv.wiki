
**VIDEOS TABLE**
|Key   |Type   |
|---|---|
|ID   | unique id  |
|URL   | string  |
|TITLE   |  string |
|PUBLISHED   | int(date)  |
|SOURCE   | string  |
|CHANNEL   | string  |
|DURATION   | int  |
|ARCHIVED   | bool |
|FREE_TO_REUSE   | bool |
|AUTHORISED_TO_REUSE   | bool |


**AUTHOR TABLE**
|Key   |Type   |
|---|---|
|ID   | unique id  |
|NAME   | string  |
|PROFILE_IMAGE | string |

**VIDEO_AUTHOR TABLE**
|Key   |Type   |
|---|---|
|ID   | unique id  |
|VIDEO_ID   | string  |
|AUTHOR_ID   | string  |


**SECTION TABLE**
|Key   |Type   |
|---|---|
|ID   | unique id  |
|TITLE   | string  |

**CATEGORY TABLE**
|Key   |Type   |
|---|---|
|ID   | unique id  |
|TITLE   | string  |

**SECTION_VIDEO TABLE**
|Key   |Type   |
|---|---|
|ID   | unique id  |
|SECTION_ID   | string  |
|VIDEO_ID   | string  |

**CATEGORY_SECTION TABLE**
|Key   |Type   |
|---|---|
|ID   | unique id  |
|CATEGORY_ID   | string  |
|SECTION_ID   | string  |
