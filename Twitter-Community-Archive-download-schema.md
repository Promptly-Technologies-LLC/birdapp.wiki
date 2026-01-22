``` json
{
  "$schema": "http://json-schema.org/schema#",
  "type": "object",
  "properties": {
    "upload-options": {
      "type": "object",
      "properties": {
        "keepPrivate": {
          "type": "boolean"
        },
        "uploadLikes": {
          "type": "boolean"
        },
        "startDate": {
          "type": "string"
        },
        "endDate": {
          "type": "string"
        }
      },
      "required": [
        "endDate",
        "keepPrivate",
        "startDate",
        "uploadLikes"
      ]
    },
    "profile": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "profile": {
            "type": "object",
            "properties": {
              "description": {
                "type": "object",
                "properties": {
                  "bio": {
                    "type": "string"
                  },
                  "website": {
                    "type": "string"
                  },
                  "location": {
                    "type": "string"
                  }
                },
                "required": [
                  "bio",
                  "location",
                  "website"
                ]
              },
              "avatarMediaUrl": {
                "type": "string"
              },
              "headerMediaUrl": {
                "type": "string"
              }
            },
            "required": [
              "avatarMediaUrl",
              "description",
              "headerMediaUrl"
            ]
          }
        },
        "required": [
          "profile"
        ]
      }
    },
    "account": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "account": {
            "type": "object",
            "properties": {
              "createdVia": {
                "type": "string"
              },
              "username": {
                "type": "string"
              },
              "accountId": {
                "type": "string"
              },
              "createdAt": {
                "type": "string"
              },
              "accountDisplayName": {
                "type": "string"
              }
            },
            "required": [
              "accountDisplayName",
              "accountId",
              "createdAt",
              "createdVia",
              "username"
            ]
          }
        },
        "required": [
          "account"
        ]
      }
    },
    "tweets": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "tweet": {
            "type": "object",
            "properties": {
              "edit_info": {
                "type": "object",
                "properties": {
                  "initial": {
                    "type": "object",
                    "properties": {
                      "editTweetIds": {
                        "type": "array",
                        "items": {
                          "type": "string"
                        }
                      },
                      "editableUntil": {
                        "type": "string"
                      },
                      "editsRemaining": {
                        "type": "string"
                      },
                      "isEditEligible": {
                        "type": "boolean"
                      }
                    },
                    "required": [
                      "editTweetIds",
                      "editableUntil",
                      "editsRemaining",
                      "isEditEligible"
                    ]
                  },
                  "edit": {
                    "type": "object",
                    "properties": {
                      "initialTweetId": {
                        "type": "string"
                      },
                      "editControlInitial": {
                        "type": "object",
                        "properties": {
                          "editTweetIds": {
                            "type": "array",
                            "items": {
                              "type": "string"
                            }
                          },
                          "editableUntil": {
                            "type": "string"
                          },
                          "editsRemaining": {
                            "type": "string"
                          },
                          "isEditEligible": {
                            "type": "boolean"
                          }
                        },
                        "required": [
                          "editTweetIds",
                          "editableUntil",
                          "editsRemaining",
                          "isEditEligible"
                        ]
                      }
                    },
                    "required": [
                      "editControlInitial",
                      "initialTweetId"
                    ]
                  }
                }
              },
              "retweeted": {
                "type": "boolean"
              },
              "source": {
                "type": "string"
              },
              "entities": {
                "type": "object",
                "properties": {
                  "hashtags": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "properties": {
                        "text": {
                          "type": "string"
                        },
                        "indices": {
                          "type": "array",
                          "items": {
                            "type": "string"
                          }
                        }
                      },
                      "required": [
                        "indices",
                        "text"
                      ]
                    }
                  },
                  "symbols": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "properties": {
                        "text": {
                          "type": "string"
                        },
                        "indices": {
                          "type": "array",
                          "items": {
                            "type": "string"
                          }
                        }
                      },
                      "required": [
                        "indices",
                        "text"
                      ]
                    }
                  },
                  "user_mentions": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "properties": {
                        "name": {
                          "type": "string"
                        },
                        "screen_name": {
                          "type": "string"
                        },
                        "indices": {
                          "type": "array",
                          "items": {
                            "type": "string"
                          }
                        },
                        "id_str": {
                          "type": "string"
                        },
                        "id": {
                          "type": "string"
                        }
                      },
                      "required": [
                        "id",
                        "id_str",
                        "indices",
                        "name",
                        "screen_name"
                      ]
                    }
                  },
                  "urls": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "properties": {
                        "url": {
                          "type": "string"
                        },
                        "expanded_url": {
                          "type": "string"
                        },
                        "display_url": {
                          "type": "string"
                        },
                        "indices": {
                          "type": "array",
                          "items": {
                            "type": "string"
                          }
                        }
                      },
                      "required": [
                        "display_url",
                        "expanded_url",
                        "indices",
                        "url"
                      ]
                    }
                  },
                  "media": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "properties": {
                        "expanded_url": {
                          "type": "string"
                        },
                        "indices": {
                          "type": "array",
                          "items": {
                            "type": "string"
                          }
                        },
                        "url": {
                          "type": "string"
                        },
                        "media_url": {
                          "type": "string"
                        },
                        "id_str": {
                          "type": "string"
                        },
                        "id": {
                          "type": "string"
                        },
                        "media_url_https": {
                          "type": "string"
                        },
                        "sizes": {
                          "type": "object",
                          "properties": {
                            "medium": {
                              "type": "object",
                              "properties": {
                                "w": {
                                  "type": "string"
                                },
                                "h": {
                                  "type": "string"
                                },
                                "resize": {
                                  "type": "string"
                                }
                              },
                              "required": [
                                "h",
                                "resize",
                                "w"
                              ]
                            },
                            "large": {
                              "type": "object",
                              "properties": {
                                "w": {
                                  "type": "string"
                                },
                                "h": {
                                  "type": "string"
                                },
                                "resize": {
                                  "type": "string"
                                }
                              },
                              "required": [
                                "h",
                                "resize",
                                "w"
                              ]
                            },
                            "small": {
                              "type": "object",
                              "properties": {
                                "w": {
                                  "type": "string"
                                },
                                "h": {
                                  "type": "string"
                                },
                                "resize": {
                                  "type": "string"
                                }
                              },
                              "required": [
                                "h",
                                "resize",
                                "w"
                              ]
                            },
                            "thumb": {
                              "type": "object",
                              "properties": {
                                "w": {
                                  "type": "string"
                                },
                                "h": {
                                  "type": "string"
                                },
                                "resize": {
                                  "type": "string"
                                }
                              },
                              "required": [
                                "h",
                                "resize",
                                "w"
                              ]
                            }
                          },
                          "required": [
                            "large",
                            "medium",
                            "small",
                            "thumb"
                          ]
                        },
                        "type": {
                          "type": "string"
                        },
                        "display_url": {
                          "type": "string"
                        },
                        "source_status_id": {
                          "type": "string"
                        },
                        "source_user_id": {
                          "type": "string"
                        },
                        "source_user_id_str": {
                          "type": "string"
                        },
                        "source_status_id_str": {
                          "type": "string"
                        }
                      },
                      "required": [
                        "display_url",
                        "expanded_url",
                        "id",
                        "id_str",
                        "indices",
                        "media_url",
                        "media_url_https",
                        "sizes",
                        "type",
                        "url"
                      ]
                    }
                  }
                },
                "required": [
                  "hashtags",
                  "symbols",
                  "urls",
                  "user_mentions"
                ]
              },
              "display_text_range": {
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "favorite_count": {
                "type": "string"
              },
              "in_reply_to_status_id_str": {
                "type": "string"
              },
              "id_str": {
                "type": "string"
              },
              "in_reply_to_user_id": {
                "type": "string"
              },
              "truncated": {
                "type": "boolean"
              },
              "retweet_count": {
                "type": "string"
              },
              "id": {
                "type": "string"
              },
              "in_reply_to_status_id": {
                "type": "string"
              },
              "created_at": {
                "type": "string"
              },
              "favorited": {
                "type": "boolean"
              },
              "full_text": {
                "type": "string"
              },
              "lang": {
                "type": "string"
              },
              "in_reply_to_screen_name": {
                "type": "string"
              },
              "in_reply_to_user_id_str": {
                "type": "string"
              },
              "possibly_sensitive": {
                "type": "boolean"
              },
              "extended_entities": {
                "type": "object",
                "properties": {
                  "media": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "properties": {
                        "expanded_url": {
                          "type": "string"
                        },
                        "indices": {
                          "type": "array",
                          "items": {
                            "type": "string"
                          }
                        },
                        "url": {
                          "type": "string"
                        },
                        "media_url": {
                          "type": "string"
                        },
                        "id_str": {
                          "type": "string"
                        },
                        "id": {
                          "type": "string"
                        },
                        "media_url_https": {
                          "type": "string"
                        },
                        "sizes": {
                          "type": "object",
                          "properties": {
                            "medium": {
                              "type": "object",
                              "properties": {
                                "w": {
                                  "type": "string"
                                },
                                "h": {
                                  "type": "string"
                                },
                                "resize": {
                                  "type": "string"
                                }
                              },
                              "required": [
                                "h",
                                "resize",
                                "w"
                              ]
                            },
                            "large": {
                              "type": "object",
                              "properties": {
                                "w": {
                                  "type": "string"
                                },
                                "h": {
                                  "type": "string"
                                },
                                "resize": {
                                  "type": "string"
                                }
                              },
                              "required": [
                                "h",
                                "resize",
                                "w"
                              ]
                            },
                            "small": {
                              "type": "object",
                              "properties": {
                                "w": {
                                  "type": "string"
                                },
                                "h": {
                                  "type": "string"
                                },
                                "resize": {
                                  "type": "string"
                                }
                              },
                              "required": [
                                "h",
                                "resize",
                                "w"
                              ]
                            },
                            "thumb": {
                              "type": "object",
                              "properties": {
                                "w": {
                                  "type": "string"
                                },
                                "h": {
                                  "type": "string"
                                },
                                "resize": {
                                  "type": "string"
                                }
                              },
                              "required": [
                                "h",
                                "resize",
                                "w"
                              ]
                            }
                          },
                          "required": [
                            "large",
                            "medium",
                            "small",
                            "thumb"
                          ]
                        },
                        "type": {
                          "type": "string"
                        },
                        "display_url": {
                          "type": "string"
                        },
                        "video_info": {
                          "type": "object",
                          "properties": {
                            "aspect_ratio": {
                              "type": "array",
                              "items": {
                                "type": "string"
                              }
                            },
                            "variants": {
                              "type": "array",
                              "items": {
                                "type": "object",
                                "properties": {
                                  "bitrate": {
                                    "type": "string"
                                  },
                                  "content_type": {
                                    "type": "string"
                                  },
                                  "url": {
                                    "type": "string"
                                  }
                                },
                                "required": [
                                  "content_type",
                                  "url"
                                ]
                              }
                            },
                            "duration_millis": {
                              "type": "string"
                            }
                          },
                          "required": [
                            "aspect_ratio",
                            "variants"
                          ]
                        },
                        "source_status_id": {
                          "type": "string"
                        },
                        "source_user_id": {
                          "type": "string"
                        },
                        "additional_media_info": {
                          "type": "object",
                          "properties": {
                            "monetizable": {
                              "type": "boolean"
                            }
                          },
                          "required": [
                            "monetizable"
                          ]
                        },
                        "source_user_id_str": {
                          "type": "string"
                        },
                        "source_status_id_str": {
                          "type": "string"
                        }
                      },
                      "required": [
                        "display_url",
                        "expanded_url",
                        "id",
                        "id_str",
                        "indices",
                        "media_url",
                        "media_url_https",
                        "sizes",
                        "type",
                        "url"
                      ]
                    }
                  }
                },
                "required": [
                  "media"
                ]
              }
            },
            "required": [
              "created_at",
              "display_text_range",
              "edit_info",
              "entities",
              "favorite_count",
              "favorited",
              "full_text",
              "id",
              "id_str",
              "lang",
              "retweet_count",
              "retweeted",
              "source",
              "truncated"
            ]
          }
        },
        "required": [
          "tweet"
        ]
      }
    },
    "follower": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "follower": {
            "type": "object",
            "properties": {
              "accountId": {
                "type": "string"
              },
              "userLink": {
                "type": "string"
              }
            },
            "required": [
              "accountId",
              "userLink"
            ]
          }
        },
        "required": [
          "follower"
        ]
      }
    },
    "following": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "following": {
            "type": "object",
            "properties": {
              "accountId": {
                "type": "string"
              },
              "userLink": {
                "type": "string"
              }
            },
            "required": [
              "accountId",
              "userLink"
            ]
          }
        },
        "required": [
          "following"
        ]
      }
    },
    "note-tweet": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "noteTweet": {
            "type": "object",
            "properties": {
              "noteTweetId": {
                "type": "string"
              },
              "updatedAt": {
                "type": "string"
              },
              "lifecycle": {
                "type": "object",
                "properties": {
                  "value": {
                    "type": "string"
                  },
                  "name": {
                    "type": "string"
                  },
                  "originalName": {
                    "type": "string"
                  },
                  "annotations": {
                    "type": "object"
                  }
                },
                "required": [
                  "annotations",
                  "name",
                  "originalName",
                  "value"
                ]
              },
              "createdAt": {
                "type": "string"
              },
              "core": {
                "type": "object",
                "properties": {
                  "styletags": {
                    "type": "array"
                  },
                  "urls": {
                    "type": "array"
                  },
                  "text": {
                    "type": "string"
                  },
                  "mentions": {
                    "type": "array"
                  },
                  "cashtags": {
                    "type": "array"
                  },
                  "hashtags": {
                    "type": "array"
                  }
                },
                "required": [
                  "cashtags",
                  "hashtags",
                  "mentions",
                  "styletags",
                  "text",
                  "urls"
                ]
              }
            },
            "required": [
              "core",
              "createdAt",
              "lifecycle",
              "noteTweetId",
              "updatedAt"
            ]
          }
        },
        "required": [
          "noteTweet"
        ]
      }
    },
    "like": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "like": {
            "type": "object",
            "properties": {
              "tweetId": {
                "type": "string"
              },
              "fullText": {
                "type": "string"
              },
              "expandedUrl": {
                "type": "string"
              }
            },
            "required": [
              "expandedUrl",
              "tweetId"
            ]
          }
        },
        "required": [
          "like"
        ]
      }
    },
    "community-tweet": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "tweet": {
            "type": "object",
            "properties": {
              "retweeted": {
                "type": "boolean"
              },
              "source": {
                "type": "string"
              },
              "entities": {
                "type": "object",
                "properties": {
                  "hashtags": {
                    "type": "array"
                  },
                  "symbols": {
                    "type": "array"
                  },
                  "user_mentions": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "properties": {
                        "name": {
                          "type": "string"
                        },
                        "screen_name": {
                          "type": "string"
                        },
                        "indices": {
                          "type": "array",
                          "items": {
                            "type": "string"
                          }
                        },
                        "id_str": {
                          "type": "string"
                        },
                        "id": {
                          "type": "string"
                        }
                      },
                      "required": [
                        "id",
                        "id_str",
                        "indices",
                        "name",
                        "screen_name"
                      ]
                    }
                  },
                  "urls": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "properties": {
                        "url": {
                          "type": "string"
                        },
                        "expanded_url": {
                          "type": "string"
                        },
                        "display_url": {
                          "type": "string"
                        },
                        "indices": {
                          "type": "array",
                          "items": {
                            "type": "string"
                          }
                        }
                      },
                      "required": [
                        "display_url",
                        "expanded_url",
                        "indices",
                        "url"
                      ]
                    }
                  }
                },
                "required": [
                  "hashtags",
                  "symbols",
                  "urls",
                  "user_mentions"
                ]
              },
              "display_text_range": {
                "type": "array",
                "items": {
                  "type": "string"
                }
              },
              "favorite_count": {
                "type": "string"
              },
              "in_reply_to_status_id_str": {
                "type": "string"
              },
              "id_str": {
                "type": "string"
              },
              "scopes": {
                "type": "object",
                "properties": {
                  "followers": {
                    "type": "boolean"
                  }
                },
                "required": [
                  "followers"
                ]
              },
              "in_reply_to_user_id": {
                "type": "string"
              },
              "truncated": {
                "type": "boolean"
              },
              "retweet_count": {
                "type": "string"
              },
              "id": {
                "type": "string"
              },
              "in_reply_to_status_id": {
                "type": "string"
              },
              "community_id": {
                "type": "string"
              },
              "community_id_str": {
                "type": "string"
              },
              "created_at": {
                "type": "string"
              },
              "favorited": {
                "type": "boolean"
              },
              "full_text": {
                "type": "string"
              },
              "lang": {
                "type": "string"
              },
              "in_reply_to_screen_name": {
                "type": "string"
              },
              "in_reply_to_user_id_str": {
                "type": "string"
              },
              "possibly_sensitive": {
                "type": "boolean"
              }
            },
            "required": [
              "community_id",
              "community_id_str",
              "created_at",
              "display_text_range",
              "entities",
              "favorite_count",
              "favorited",
              "full_text",
              "id",
              "id_str",
              "lang",
              "retweet_count",
              "retweeted",
              "scopes",
              "source",
              "truncated"
            ]
          }
        },
        "required": [
          "tweet"
        ]
      }
    }
  },
  "required": [
    "account",
    "community-tweet",
    "follower",
    "following",
    "like",
    "note-tweet",
    "profile",
    "tweets",
    "upload-options"
  ]
}
```